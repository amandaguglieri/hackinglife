
# Arduino


## Basic installation

Basic installation with a LAFVIN ESP32 Basic Starter Kit. 

**Step 1**
Download Arduino IDE from: https://support.arduino.cc/hc/en-us/articles/360019833020-Download-and-install-Arduino-IDE
   In my case, the Linux version one, arduino-ide_2.3.10_Linux_64bit.AppImage
   Add execution permission
   Double click to install and run.
   My special case of troubleshooting: due to an incorrect /etc/hosts (so many labs and some mistakes :D), IPV6 connection could not be establish. Correct /etc/hosts and now it will go smoothly. Also, not my case, but it may happen that the library FUSE is not installed. To solve:
   
```bash
sudo apt-get -y install libfuse2
```
 

**Step 2.**
Add the ESP32 board extension. In my case, I bought the "LAFVIN ESP32 Basic Starter Kit". So, to install the board: 
In Arduino IDE, go to File → Preferences. In "Additional boards manager URLs", paste: 

```text
https://espressif.github.io/arduino-esp32/package_esp32_index.json
```

Open Tools → Board → Boards Manager, search esp32, and install “esp32 by Espressif Systems”. Don’t pick “Arduino ESP32 Boards”, which is only for Arduino’s own Nano ESP32. It’s a large download, so do it at home rather than on the workshop WiFi.


**Step 3** 
Give Linux permission to use the USB port

```bash
sudo usermod -aG dialout $USER
```

If your command groups already returns the dialout group you are already set.


**Step 4**
Plug in the board and check that Linux sees it

```bash
ls /dev/ttyUSB* /dev/ttyACM*
```

You should see something like /dev/ttyUSB0. Linux already includes the drivers, so there’s nothing to install.

Nothing appears? Run sudo dmesg | tail -20 right after plugging in. If you see the CH340 connecting and then disconnecting, a package called brltty (a braille screen reader) is grabbing the port. Remove it with sudo apt remove brltty.

Kali is in a virtual machine? You need to pass the USB device through to the VM (in VirtualBox: Devices → USB).


**Step 5**
Select the board and port:
Tools → Board → esp32 → ESP32 Dev Module. “DOIT ESP32 DEVKIT V1”, which the LAFVIN manual may mention, also works.
Tools → Port → /dev/ttyUSB0

## Basic test

### **First test: blink the onboard LED**

Launch:

```

```

Paste this into a new sketch and click Upload (the → arrow):

```arduino
void setup() {
  pinMode(2, OUTPUT);
  Serial.begin(115200);
}

void loop() {
  digitalWrite(2, HIGH);
  Serial.println("LED on");
  delay(500);
  digitalWrite(2, LOW);
  Serial.println("LED off");
  delay(500);
}
```

The small blue LED on the board should blink. Open Tools → Serial Monitor and set it to 115200 baud to see the messages.
Upload stuck on “Connecting……___”? Hold the BOOT button on the board until the upload starts, then release it.

### **Second test for the wireless part**
Open File → Examples → WiFi → WiFiScan and upload it. The Serial Monitor will list nearby WiFi networks. That’s a nice warm-up for the workshop’s wireless section.

```
#include <WiFi.h>

const char* ssid     = "<SSID>";
const char* password = "<password>";

const int LED = 2;

void connectWiFi() {
  Serial.printf("Connecting to %s", ssid);
  WiFi.begin(ssid, password);

  unsigned long start = millis();
  while (WiFi.status() != WL_CONNECTED && millis() - start < 15000) {
    delay(500);
    Serial.print(".");
  }
  Serial.println();

  if (WiFi.status() == WL_CONNECTED) {
    digitalWrite(LED, HIGH);
    Serial.println("Connected!");
    Serial.print("IP address: ");  Serial.println(WiFi.localIP());
    Serial.print("Gateway:    ");  Serial.println(WiFi.gatewayIP());
    Serial.print("MAC:        ");  Serial.println(WiFi.macAddress());
    Serial.print("RSSI:       ");  Serial.print(WiFi.RSSI()); Serial.println(" dBm");
  } else {
    digitalWrite(LED, LOW);
    Serial.printf("Failed, status code: %d\n", WiFi.status());
  }
}

void setup() {
  Serial.begin(115200);
  pinMode(LED, OUTPUT);
  WiFi.mode(WIFI_STA);   // station mode: join an existing network
  connectWiFi();
}

void loop() {
  if (WiFi.status() != WL_CONNECTED) {
    digitalWrite(LED, LOW);
    Serial.println("WiFi lost, reconnecting...");
    WiFi.disconnect();
    connectWiFi();
  }
  delay(5000);
}
```

Open Tools → Serial Monitor at 115200 baud. If you see nothing, press the **EN** button on the board to restart it and print the output again.


Expected output:

```
Connecting to MyNetwork.....
Connected!
IP address: 192.168.1.42
Gateway:    192.168.1.1
MAC:        24:6F:28:XX:XX:XX
RSSI:       -58 dBm
```


### **Bonus test: control the LED from your browser**

The ESP32 runs a small web server. Open its address in a browser on any device on your home network, including your laptop on Ethernet, and switch the blue LED on or off.

```
#include <WiFi.h>
#include <WebServer.h>
#include <ESPmDNS.h>

const char* ssid     = "YOUR_SSID";
const char* password = "YOUR_PASSWORD";

const int LED = 2;
bool ledOn = false;

WebServer server(80);

String page() {
  String state = ledOn ? "ON" : "OFF";
  return "<!DOCTYPE html><html><head>"
         "<meta name='viewport' content='width=device-width,initial-scale=1'>"
         "<title>ESP32 LED</title>"
         "<style>body{font-family:sans-serif;text-align:center;margin-top:40px}"
         "a{display:inline-block;padding:14px 28px;margin:8px;font-size:20px;"
         "color:#fff;text-decoration:none;border-radius:8px}"
         ".on{background:#2e7d32}.off{background:#c62828}</style></head><body>"
         "<h1>ESP32 LED</h1><p>LED is <b>" + state + "</b></p>"
         "<a class='on' href='/on'>ON</a><a class='off' href='/off'>OFF</a>"
         "</body></html>";
}

void handleRoot() { server.send(200, "text/html", page()); }

void handleOn() {
  ledOn = true;
  digitalWrite(LED, HIGH);
  Serial.println("LED on (from browser)");
  server.sendHeader("Location", "/");
  server.send(303);
}

void handleOff() {
  ledOn = false;
  digitalWrite(LED, LOW);
  Serial.println("LED off (from browser)");
  server.sendHeader("Location", "/");
  server.send(303);
}

void setup() {
  Serial.begin(115200);
  pinMode(LED, OUTPUT);

  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);
  Serial.print("Connecting");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println();
  Serial.print("Open http://");
  Serial.println(WiFi.localIP());

  if (MDNS.begin("esp32")) {
    Serial.println("Or open http://esp32.local");
  }

  server.on("/", handleRoot);
  server.on("/on", handleOn);
  server.on("/off", handleOff);
  server.begin();
}

void loop() {
  server.handleClient();
}
```


Upload the sketch, open the Serial Monitor, and go to the address it prints, for example http://192.168.1.33. It works from your phone too, as long as the phone is on the same WiFi.

You can also test it from a terminal:

```bash
curl http://192.168.1.33/on
curl http://192.168.1.33/off

# After adding esp32.local to your /etc/hosts, you also can:
curl http://esp32.local/on
curl http://esp32.local/off
```

This server has no login. Anyone on your network can switch the LED. That’s fine for a test, but keep it in mind before connecting something that matters, like a relay or lock.


### Third test: read a button

The BOOT button on the board is connected to GPIO 0, so you can use it as an input. Each press toggles the LED.

```
const int LED = 2;
const int BUTTON = 0;   // the BOOT button

bool ledOn = false;
bool lastState = HIGH;

void setup() {
  Serial.begin(115200);
  pinMode(LED, OUTPUT);
  pinMode(BUTTON, INPUT_PULLUP);   // reads HIGH normally, LOW when pressed
}

void loop() {
  bool state = digitalRead(BUTTON);

  if (lastState == HIGH && state == LOW) {   // just pressed
    ledOn = !ledOn;
    digitalWrite(LED, ledOn ? HIGH : LOW);
    Serial.println(ledOn ? "Button: LED on" : "Button: LED off");
    delay(50);   // debounce: ignore contact bounce
  }

  lastState = state;
}
```


What it teaches:

- **`INPUT_PULLUP`** keeps the pin at HIGH until the button connects it to ground. That’s why “pressed” means `LOW`.
- **Edge detection**: comparing with `lastState` means one press gives one toggle, not a flood of them while you hold the button.
- **Debounce**: mechanical buttons “bounce” for a few milliseconds when pressed, and the short delay hides that.

Pressing BOOT while the sketch runs is fine. Just don’t hold BOOT while pressing EN, because that puts the board into upload mode.

### Fourth test: dim the LED from the browser

Instead of on/off, a slider on a web page sets the brightness from 0 to 255. This uses PWM: the pin switches on and off very quickly, and the share of “on” time sets how bright the LED looks.


```
const int LED = 2;
int brightness = 0;

WebServer server(80);

const char PAGE[] = R"rawliteral(
<!DOCTYPE html><html><head>
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>ESP32 Dimmer</title>
<style>body{font-family:sans-serif;text-align:center;margin-top:40px}input{width:80%}</style>
</head><body>
<h1>ESP32 Dimmer</h1>
<p>Brightness: <b id="v">%V%</b></p>
<input type="range" min="0" max="255" value="%V%"
  oninput="document.getElementById('v').textContent=this.value"
  onchange="fetch('/set?v='+this.value)">
</body></html>
)rawliteral";

void handleRoot() {
  String html = PAGE;
  html.replace("%V%", String(brightness));
  server.send(200, "text/html", html);
}

void handleSet() {
  if (server.hasArg("v")) {
    brightness = constrain(server.arg("v").toInt(), 0, 255);
    analogWrite(LED, brightness);
    Serial.printf("Brightness: %d\n", brightness);
  }
  server.send(200, "text/plain", String(brightness));
}

void setup() {
  Serial.begin(115200);
  pinMode(LED, OUTPUT);

  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);
  Serial.print("Connecting");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println();
  Serial.print("Open http://");
  Serial.println(WiFi.localIP());

  server.on("/", handleRoot);
  server.on("/set", handleSet);
  server.begin();
}

void loop() {
  server.handleClient();
}
```


```
curl "http://esp32.local/set?v=30"     # dim
curl "http://esp32.local/set?v=255"    # full
curl "http://esp32.local/set?v=0"      # off
```

Also go to http://esp32.local