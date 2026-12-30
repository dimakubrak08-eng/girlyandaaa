name: APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - name: Sources
        run: |
          mkdir -p app/src/main/java/ru/girl/app
          cat > settings.gradle <<'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          include ':app'
          EOF
          cat > app/build.gradle <<'EOF'
          plugins { id 'com.android.application' version '8.5.2' }
          android {
            namespace 'ru.girl.app'
            compileSdk 34
            defaultConfig { applicationId 'ru.girl.app'; minSdk 23; targetSdk 34; versionCode 1; versionName '1.0' }
          }
          EOF
          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
            <uses-permission android:name="android.permission.BLUETOOTH" android:maxSdkVersion="30"/>
            <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" android:maxSdkVersion="30"/>
            <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" android:maxSdkVersion="30"/>
            <uses-permission android:name="android.permission.BLUETOOTH_SCAN" android:usesPermissionFlags="neverForLocation"/>
            <uses-permission android:name="android.permission.BLUETOOTH_CONNECT"/>
            <uses-permission android:name="android.permission.RECORD_AUDIO"/>
            <uses-permission android:name="android.permission.USE_EXACT_ALARM"/>
            <uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" android:maxSdkVersion="32"/>
            <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>
            <application android:label="Гирлянда" android:theme="@android:style/Theme.DeviceDefault">
              <activity android:name=".MainActivity" android:exported="true">
                <intent-filter>
                  <action android:name="android.intent.action.MAIN"/>
                  <category android:name="android.intent.category.LAUNCHER"/>
                </intent-filter>
              </activity>
              <receiver android:name=".Alarms" android:exported="false">
                <intent-filter><action android:name="android.intent.action.BOOT_COMPLETED"/></intent-filter>
              </receiver>
            </application>
          </manifest>
          EOF
          cat > app/src/main/java/ru/girl/app/MainActivity.java <<'EOF'
          package ru.girl.app;

          import android.app.*;
          import android.bluetooth.*;
          import android.bluetooth.le.*;
          import android.media.*;
          import android.os.*;
          import android.widget.*;
          import java.util.*;

          public class MainActivity extends Activity {
            LinearLayout box; TextView status;
            BluetoothGatt gatt; BluetoothGattCharacteristic ch;
            volatile boolean music;

            protected void onCreate(Bundle b) {
              super.onCreate(b);
              box = new LinearLayout(this); box.setOrientation(LinearLayout.VERTICAL);
              box.setPadding(40, 80, 40, 40);
              ScrollView scroll = new ScrollView(this); scroll.addView(box); setContentView(scroll);
              status = new TextView(this); status.setText("Закройте LED LAMP и подключитесь"); box.addView(status);
              button("Подключиться", this::scan);
              button("Включить", () -> power(1));
              button("Выключить", () -> power(0));
              button("Красный", () -> color(255, 0, 0));
              button("Зелёный", () -> color(0, 255, 0));
              button("Синий", () -> color(0, 0, 255));
              button("Тёплый", () -> color(255, 170, 68));
              button("Фиолетовый", () -> color(255, 0, 255));
              slider("Яркость", 1);
              slider("Скорость эффекта", 2);
              button("Следующий эффект", new Runnable() {
                int n = 0;
                public void run() { send(3, 0x80 + n, 3); say("Эффект " + (n + 1)); n = (n + 1) % 29; }
              });
              button("Музыка: вкл / выкл", this::music);
              timeButton("Включать в", "on", 8);
              timeButton("Выключать в", "off", 0);
              Switch sw = new Switch(this); sw.setText("Расписание");
              sw.setChecked(prefs().getBoolean("timer", false)); box.addView(sw);
              sw.setOnCheckedChangeListener((v, checked) -> {
                prefs().edit().putBoolean("timer", checked).apply(); Alarms.plan(this);
                say(!checked ? "Расписание выключено" : prefs().getString("mac", null) == null
                  ? "Расписание включено. Один раз подключитесь к гирлянде" : "Расписание включено");
              });
              Alarms.plan(this);
            }

            android.content.SharedPreferences prefs() { return getSharedPreferences("s", 0); }
            void timeButton(String label, String key, int def) {
              Button x = new Button(this); box.addView(x);
              Runnable show = () -> x.setText(label + String.format(" %02d:%02d",
                prefs().getInt(key + "H", def), prefs().getInt(key + "M", 0)));
              show.run();
              x.setOnClickListener(v -> new TimePickerDialog(this, (p, h, m) -> {
                prefs().edit().putInt(key + "H", h).putInt(key + "M", m).apply(); show.run(); Alarms.plan(this);
              }, prefs().getInt(key + "H", def), prefs().getInt(key + "M", 0), true).show());
            }

            void music() {
              if (music) { music = false; say("Мигание остановлено"); return; }
              if (ch == null) { say("Сначала подключитесь"); return; }
              if (checkSelfPermission("android.permission.RECORD_AUDIO") != 0) {
                requestPermissions(new String[]{"android.permission.RECORD_AUDIO"}, 2); say("Разрешите микрофон и нажмите ещё раз"); return; }
              music = true; say("Слушаю музыку");
              new Thread(() -> {
                int min = AudioRecord.getMinBufferSize(44100, 16, 2);
                AudioRecord rec = new AudioRecord(1, 44100, 16, 2, Math.max(min, 17640));
                short[] buf = new short[4410];
                int[][] c = {{255,0,0},{0,255,0},{0,0,255},{255,0,255},{255,170,0},{0,255,255}};
                double avg = 0; int n = 0; boolean lit = false;
                rec.startRecording();
                while (music) {
                  int len = rec.read(buf, 0, buf.length);
                  if (len <= 0) break;
                  double sum = 0;
                  for (int i = 0; i < len; i++) sum += (double) buf[i] * buf[i];
                  double level = Math.sqrt(sum / len);
                  boolean beat = level > 800 && level > avg * 1.25;
                  avg = avg * 0.9 + level * 0.1;
                  if (beat != lit) {
                    lit = beat;
                    int[] k = beat ? c[n++ % c.length] : new int[]{0, 0, 0};
                    runOnUiThread(() -> { if (music && ch != null) color(k[0], k[1], k[2]); });
                  }
                }
                music = false; rec.release();
              }).start();
            }

            protected void onStop() { music = false; super.onStop(); }

            void button(String text, Runnable r) {
              Button x = new Button(this); x.setText(text); x.setOnClickListener(v -> r.run()); box.addView(x);
            }
            void slider(String text, int cmd) {
              TextView t = new TextView(this); t.setText(text); box.addView(t);
              SeekBar s = new SeekBar(this); s.setMax(99); s.setProgress(70); box.addView(s);
              s.setOnSeekBarChangeListener(new SeekBar.OnSeekBarChangeListener() {
                public void onProgressChanged(SeekBar a, int p, boolean u) {}
                public void onStartTrackingTouch(SeekBar a) {}
                public void onStopTrackingTouch(SeekBar a) { send(cmd, a.getProgress() + 1, 0); }
              });
            }
            void say(String t) { runOnUiThread(() -> status.setText(t)); }

            void scan() {
              String[] need = Build.VERSION.SDK_INT >= 31
                ? new String[]{"android.permission.BLUETOOTH_SCAN", "android.permission.BLUETOOTH_CONNECT"}
                : new String[]{"android.permission.ACCESS_FINE_LOCATION"};
              for (String p : need)
                if (checkSelfPermission(p) != 0) { requestPermissions(need, 1); say("Разрешите доступ и нажмите ещё раз"); return; }
              BluetoothAdapter a = BluetoothAdapter.getDefaultAdapter();
              if (a == null || !a.isEnabled()) { say("Включите Bluetooth"); return; }
              BluetoothLeScanner sc = a.getBluetoothLeScanner();
              List<BluetoothDevice> found = new ArrayList<>();
              ArrayAdapter<String> names = new ArrayAdapter<>(this, android.R.layout.simple_list_item_1);
              ScanCallback cb = new ScanCallback() {
                public void onScanResult(int type, ScanResult r) {
                  BluetoothDevice d = r.getDevice();
                  if (d.getName() != null && !found.contains(d)) { found.add(d); names.add(d.getName() + "\n" + d.getAddress()); }
                }
              };
              sc.startScan(cb);
              new AlertDialog.Builder(this).setTitle("Выберите гирлянду")
                .setAdapter(names, (dlg, i) -> connect(found.get(i)))
                .setOnDismissListener(dlg -> sc.stopScan(cb)).show();
            }

            void connect(BluetoothDevice d) {
              if (gatt != null) gatt.close();
              ch = null; say("Подключаюсь…");
              prefs().edit().putString("mac", d.getAddress()).apply();
              gatt = d.connectGatt(this, false, new BluetoothGattCallback() {
                public void onConnectionStateChange(BluetoothGatt g, int s, int state) {
                  if (state == BluetoothProfile.STATE_CONNECTED) g.discoverServices();
                  else { ch = null; say("Нет связи, подключитесь снова (код " + s + ")"); g.close(); }
                }
                public void onServicesDiscovered(BluetoothGatt g, int s) {
                  BluetoothGattService sv = g.getService(UUID.fromString("0000ffe0-0000-1000-8000-00805f9b34fb"));
                  if (sv != null) ch = sv.getCharacteristic(UUID.fromString("0000ffe1-0000-1000-8000-00805f9b34fb"));
                  say(ch != null ? "Подключено" : "У устройства нет FFE0/FFE1");
                }
              }, BluetoothDevice.TRANSPORT_LE);
            }

            void write(int... v) {
              if (ch == null) { say("Сначала подключитесь"); return; }
              byte[] data = new byte[v.length];
              for (int i = 0; i < v.length; i++) data[i] = (byte) v[i];
              ch.setWriteType((ch.getProperties() & 4) != 0 ? 1 : 2);
              ch.setValue(data);
              if (!gatt.writeCharacteristic(ch) && !music) say("Команда не отправлена, повторите");
            }
            void send(int cmd, int a, int b) { write(0x7e, 0xff, cmd, a, b, 0xff, 0xff, 0xff, 0xef); }
            void power(int on) { write(0x7e, 0xff, 4, on, 0xff, 0xff, 0xff, 0xff, 0xef); }
            void color(int r, int g, int b) { write(0x7e, 0xff, 5, 3, r, g, b, 0xff, 0xef); }

            protected void onDestroy() { if (gatt != null) gatt.close(); super.onDestroy(); }
          }
          EOF
          cat > app/src/main/java/ru/girl/app/Alarms.java <<'EOF'
          package ru.girl.app;

          import android.app.*;
          import android.bluetooth.*;
          import android.content.*;
          import android.os.*;
          import java.util.*;

          public class Alarms extends BroadcastReceiver {
            static void plan(Context c) {
              SharedPreferences p = c.getSharedPreferences("s", 0);
              AlarmManager am = (AlarmManager) c.getSystemService(Context.ALARM_SERVICE);
              PendingIntent open = PendingIntent.getActivity(c, 9, new Intent(c, MainActivity.class), PendingIntent.FLAG_IMMUTABLE);
              for (int on = 0; on <= 1; on++) {
                PendingIntent pi = PendingIntent.getBroadcast(c, on, new Intent(c, Alarms.class).putExtra("on", on),
                  PendingIntent.FLAG_UPDATE_CURRENT | PendingIntent.FLAG_IMMUTABLE);
                am.cancel(pi);
                if (!p.getBoolean("timer", false)) continue;
                String key = on == 1 ? "on" : "off";
                Calendar t = Calendar.getInstance();
                t.set(Calendar.HOUR_OF_DAY, p.getInt(key + "H", on == 1 ? 8 : 0));
                t.set(Calendar.MINUTE, p.getInt(key + "M", 0));
                t.set(Calendar.SECOND, 0); t.set(Calendar.MILLISECOND, 0);
                if (t.getTimeInMillis() <= System.currentTimeMillis()) t.add(Calendar.DATE, 1);
                am.setAlarmClock(new AlarmManager.AlarmClockInfo(t.getTimeInMillis(), open), pi);
              }
            }

            public void onReceive(Context c, Intent i) {
              plan(c);
              int on = i.getIntExtra("on", -1);
              String mac = c.getSharedPreferences("s", 0).getString("mac", null);
              BluetoothAdapter a = BluetoothAdapter.getDefaultAdapter();
              if (on < 0 || mac == null || a == null || !a.isEnabled()) return;
              PendingResult result = goAsync();
              Handler h = new Handler(Looper.getMainLooper());
              BluetoothGatt[] g = new BluetoothGatt[1];
              boolean[] done = {false};
              int[] tries = {0};
              Runnable end = () -> {
                if (done[0]) return;
                done[0] = true;
                if (g[0] != null) g[0].close();
                result.finish();
              };
              BluetoothGattCallback cb = new BluetoothGattCallback() {
                public void onConnectionStateChange(BluetoothGatt x, int s, int state) {
                  if (state == BluetoothProfile.STATE_CONNECTED) x.discoverServices();
                  else {
                    x.close();
                    if (!done[0] && ++tries[0] < 3) g[0] = a.getRemoteDevice(mac).connectGatt(c, false, this, 2);
                    else h.post(end);
                  }
                }
                public void onServicesDiscovered(BluetoothGatt x, int s) {
                  BluetoothGattService sv = x.getService(UUID.fromString("0000ffe0-0000-1000-8000-00805f9b34fb"));
                  BluetoothGattCharacteristic ch = sv == null ? null : sv.getCharacteristic(UUID.fromString("0000ffe1-0000-1000-8000-00805f9b34fb"));
                  if (ch == null) { h.post(end); return; }
                  ch.setWriteType((ch.getProperties() & 4) != 0 ? 1 : 2);
                  ch.setValue(new byte[]{0x7e, -1, 4, (byte) on, -1, -1, -1, -1, (byte) 0xef});
                  x.writeCharacteristic(ch);
                  h.postDelayed(end, 700);
                }
              };
              g[0] = a.getRemoteDevice(mac).connectGatt(c, false, cb, 2);
              h.postDelayed(end, 9000);
            }
          }
          EOF
      - run: gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: girlyanda-apk
          path: app/build/outputs/apk/debug/app-debug.apk
