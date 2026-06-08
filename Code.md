/*
 ============================================================
  SORTING & COUNTING MACHINE — FINAL CODE
  ESP32 + DRV8825 + Relay + Servo + SN04 + IR + Web Server
 ============================================================
  PIN SUMMARY:
  GPIO 13  → Servo (gate)
  GPIO 16  → Rack & Pinion STEP
  GPIO 17  → Rack & Pinion DIR
  GPIO 18  → Conveyor STEP
  GPIO 19  → Conveyor DIR
  GPIO 21  → Relay (DC feeder motor)
  GPIO 23  → IR Sensor
  GPIO 25  → SN04 Metal Detector
 ============================================================
*/

#include <WiFi.h>
#include <WebServer.h>
#include <ESP32Servo.h>

// ── WiFi Credentials ──────────────────────────────────────
const char* AP_SSID = "SortingMachine";     // Hotspot name
const char* AP_PASS = "12345678";           // Hotspot password (min 8 chars)

// ── Pin Definitions ───────────────────────────────────────
#define SERVO_PIN   13    // Gate servo
#define BIN_STEP    17    // Rack & Pinion STEP
#define BIN_DIR     16    // Rack & Pinion DIR
#define CONV_STEP   19    // Conveyor belt STEP
#define CONV_DIR    18    // Conveyor belt DIR
#define RELAY_PIN   21    // DC feeder motor (relay)
#define IR_PIN      23    // IR sensor
#define SN04_PIN    25    // SN04 metal detector

// ── Machine Tuning ────────────────────────────────────────
#define FEED_DELAY       250    // ms → DC motor 90° (tune if needed)
#define IR_WAIT_DELAY    2000   // ms → wait after IR detects object
#define GATE_OPEN_TIME   3000   // ms → gate stays open
#define GATE_CLOSE_TIME  1000   // ms → wait after gate closes
#define COOLDOWN_DELAY   2000   // ms → wait before next cycle
#define BIN_STEPS        400   // steps → bin left/right travel
#define BIN_STEP_US      2200   // microseconds → bin stepper speed
#define CONV_STEP_US     1800   // microseconds → conveyor speed

// ── Objects & Variables ───────────────────────────────────
WebServer server(80);
Servo gateServo;

int  metalCount    = 0;
int  nonMetalCount = 0;
bool isMetal       = false;
bool machineRunning = false;
String statusMessage = "Idle - Press START";
String lastDetected  = "none";

// ── State Machine ─────────────────────────────────────────
enum State {
  IDLE, FEEDING, DETECTING, CONVEYING,
  WAITING, SORTING, DROPPING, CLOSING,
  RETURNING, COOLDOWN
};
State currentState = IDLE;
unsigned long stateTimer = 0;

// ── Conveyor (non-blocking) ───────────────────────────────
unsigned long lastConvStep = 0;
void runConveyorStep() {
  if (micros() - lastConvStep >= (unsigned long)(CONV_STEP_US * 2)) {
    digitalWrite(CONV_STEP, HIGH);
    delayMicroseconds(CONV_STEP_US);
    digitalWrite(CONV_STEP, LOW);
    lastConvStep = micros();
  }
}

// ── Bin Stepper (blocking, calls handleClient inside) ─────
void moveBin(int steps, bool dir) {
  digitalWrite(BIN_DIR, dir ? HIGH : LOW);
  for (int i = 0; i < steps; i++) {
    digitalWrite(BIN_STEP, HIGH);
    delayMicroseconds(BIN_STEP_US);
    digitalWrite(BIN_STEP, LOW);
    delayMicroseconds(200);
    if (i % 50 == 0) server.handleClient(); // keep web server alive
  }
}

// ── HTML Page ─────────────────────────────────────────────
const char HTML_PAGE[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">

<title>Sorting Machine</title>

<style>
body{
    font-family:Arial;
    text-align:center;
    background:#111;
    color:white;
    margin:20px;
}

.card{
    background:#222;
    padding:15px;
    margin:10px;
    border-radius:10px;
}

button{
    width:120px;
    height:50px;
    margin:5px;
    font-size:18px;
}

.start{
    background:green;
    color:white;
}

.stop{
    background:red;
    color:white;
}

.reset{
    background:orange;
    color:black;
}
</style>
</head>

<body>

<h1>Sorting Machine</h1>

<div class="card">
    <button class="start" onclick="sendCmd('start')">START</button>
    <button class="stop" onclick="sendCmd('stop')">STOP</button>
    <button class="reset" onclick="sendCmd('reset')">RESET</button>
</div>

<div class="card">
    <h2>Status</h2>
    <p id="status">Loading...</p>
</div>

<div class="card">
    <h2>Metal Count</h2>
    <h1 id="metal">0</h1>
</div>

<div class="card">
    <h2>Non Metal Count</h2>
    <h1 id="nonmetal">0</h1>
</div>

<div class="card">
    <h2>Total Count</h2>
    <h1 id="total">0</h1>
</div>

<div class="card">
    <h2>Last Detected</h2>
    <h1 id="detected">None</h1>
</div>

<script>

function sendCmd(cmd)
{
    fetch('/cmd?action=' + cmd);
}

function updateData()
{
    fetch('/status')
    .then(response => response.json())
    .then(data =>
    {
        document.getElementById('status').innerHTML = data.status;
        document.getElementById('metal').innerHTML = data.metal;
        document.getElementById('nonmetal').innerHTML = data.nonmetal;
        document.getElementById('total').innerHTML = data.total;
        document.getElementById('detected').innerHTML = data.lastDetected;
    });
}

setInterval(updateData,500);
updateData();

</script>

</body>
</html>
)rawliteral";

// ── Web Handlers ──────────────────────────────────────────
void handleRoot() {
  server.send_P(200, "text/html", HTML_PAGE);
}

String getStateName(State s) {
  switch(s) {
    case IDLE:      return "IDLE";
    case FEEDING:   return "FEEDING";
    case DETECTING: return "DETECTING";
    case CONVEYING: return "CONVEYING";
    case WAITING:   return "WAITING";
    case SORTING:   return "SORTING";
    case DROPPING:  return "DROPPING";
    case CLOSING:   return "CLOSING";
    case RETURNING: return "RETURNING";
    case COOLDOWN:  return "COOLDOWN";
    default:        return "IDLE";
  }
}

void handleStatus() {
  String json = "{";
  json += "\"status\":\""      + statusMessage + "\",";
  json += "\"state\":\""       + getStateName(currentState) + "\",";
  json += "\"metal\":"         + String(metalCount) + ",";
  json += "\"nonmetal\":"      + String(nonMetalCount) + ",";
  json += "\"total\":"         + String(metalCount + nonMetalCount) + ",";
  json += "\"running\":"       + String(machineRunning ? "true" : "false") + ",";
  json += "\"lastDetected\":\"" + lastDetected + "\"";
  json += "}";
  server.send(200, "application/json", json);
}

void handleCmd() {
  String action = server.arg("action");
  if (action == "start" && !machineRunning) {
    machineRunning  = true;
    currentState    = FEEDING;
    lastDetected    = "none";
    statusMessage   = "Starting machine...";
    digitalWrite(CONV_DIR, HIGH);   // conveyor forward
  } else if (action == "stop") {
    machineRunning  = false;
    currentState    = IDLE;
    statusMessage   = "Stopped";
    lastDetected    = "none";
    digitalWrite(RELAY_PIN, HIGH);  // motor OFF
    gateServo.write(90);            // gate closed
  } else if (action == "reset") {
    machineRunning  = false;
    currentState    = IDLE;
    metalCount      = 0;
    nonMetalCount   = 0;
    lastDetected    = "none";
    statusMessage   = "Reset - Press START";
    digitalWrite(RELAY_PIN, HIGH);
    gateServo.write(90);
  }
  server.send(200, "text/plain", "OK");
}

// ── State Machine ─────────────────────────────────────────
void runStateMachine() {
  switch (currentState) {

    case FEEDING:
      statusMessage = "Feeding item...";
      digitalWrite(RELAY_PIN, LOW);     // Relay ON → motor runs
      stateTimer = millis();
      currentState = DETECTING;
      break;

    case DETECTING:
      if (millis() - stateTimer >= FEED_DELAY) {
        digitalWrite(RELAY_PIN, HIGH);  // Relay OFF → motor stops
        //isMetal      = (digitalRead(SN04_PIN) == LOW); // LOW = metal
        //lastDetected = isMetal ? "metal" : "nonmetal";
        //statusMessage = isMetal ? "Metal detected!" : "Non-metal detected!";
        currentState = CONVEYING;
      }
      break;

    case CONVEYING:

  statusMessage = "Conveying to sorter...";

  if (digitalRead(IR_PIN) == LOW)   // Object reached sorting position
  {
    bool metalDetected = false;

    // Read SN04 multiple times for reliability
    for(int i = 0; i < 10; i++)
    {
      if(digitalRead(SN04_PIN) == LOW)
      {
        metalDetected = true;
      }
      delay(2);
    }

    if(metalDetected)
    {
      isMetal = true;
      lastDetected = "metal";

      Serial.println("METAL DETECTED");
    }
    else
    {
      isMetal = false;
      lastDetected = "nonmetal";

      Serial.println("NON-METAL DETECTED");
    }

    stateTimer = millis();
    currentState = WAITING;
    statusMessage = "Object at sorting position...";
  }

  break;

    case WAITING:
      if (millis() - stateTimer >= IR_WAIT_DELAY) {
        currentState = SORTING;
      }
      break;

    case SORTING:
      statusMessage = isMetal ? "Moving LEFT (metal)..." : "Moving RIGHT (non-metal)...";
      moveBin(BIN_STEPS, isMetal ? false : true); // false=LEFT, true=RIGHT
      currentState = DROPPING;
      break;

    case DROPPING:
      statusMessage = "Dropping item...";
      gateServo.write(0);               // Open gate
      if (isMetal) metalCount++;
      else         nonMetalCount++;
      stateTimer   = millis();
      currentState = CLOSING;
      break;

    case CLOSING:
      if (millis() - stateTimer >= GATE_OPEN_TIME) {
        gateServo.write(90);            // Close gate
        stateTimer   = millis();
        currentState = RETURNING;
        statusMessage = "Returning bin to home...";
      }
      break;

    case RETURNING:
      if (millis() - stateTimer >= GATE_CLOSE_TIME) {
        moveBin(BIN_STEPS, isMetal ? true : false); // reverse direction
        stateTimer   = millis();
        currentState = COOLDOWN;
      }
      break;

    case COOLDOWN:
      statusMessage = "Ready for next item...";
      if (millis() - stateTimer >= COOLDOWN_DELAY) {
        currentState = machineRunning ? FEEDING : IDLE;
      }
      break;

    case IDLE:
    default:
      break;
  }
}

// ── Setup ─────────────────────────────────────────────────
void setup() {
  Serial.begin(115200);

  pinMode(CONV_STEP,  OUTPUT);
  pinMode(CONV_DIR,   OUTPUT);
  pinMode(BIN_STEP,   OUTPUT);
  pinMode(BIN_DIR,    OUTPUT);
  pinMode(RELAY_PIN,  OUTPUT);
  pinMode(SN04_PIN,   INPUT);
  pinMode(IR_PIN,     INPUT);

  digitalWrite(RELAY_PIN, HIGH);  // motor OFF (active LOW relay)
  digitalWrite(CONV_DIR,  HIGH);  // conveyor forward direction

  gateServo.attach(SERVO_PIN);
  gateServo.write(90);            // gate closed on start

  // Start ESP32 as Access Point (its own hotspot)
  WiFi.softAP(AP_SSID, AP_PASS);
  IPAddress IP = WiFi.softAPIP();
  Serial.println("\n✅ Hotspot Started!");
  Serial.print("📶 Connect your phone to WiFi: ");
  Serial.println(AP_SSID);
  Serial.print("🔑 Password: ");
  Serial.println(AP_PASS);
  Serial.print("📱 Then open in browser: http://");
  Serial.println(IP);   // Always 192.168.4.1

  server.on("/",       handleRoot);
  server.on("/status", handleStatus);
  server.on("/cmd",    handleCmd);
  server.begin();
  Serial.println("🌐 Web server started!");
}

// ── Loop ──────────────────────────────────────────────────
void loop() {
  server.handleClient();
  if (machineRunning) runConveyorStep();  // conveyor runs continuously
  runStateMachine();
}
