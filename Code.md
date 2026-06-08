# Sorting & Counting Machine — Firmware

> **Platform:** ESP32 | **Framework:** Arduino  
> **Actuators:** DRV8825 (×2), Relay, Servo SG90  
> **Sensors:** SN04 Inductive Proximity, IR Sensor  
> **Interface:** Wi-Fi Access Point + Web Dashboard

---

## Table of Contents

- [Pin Summary](#pin-summary)
- [Machine Tuning Constants](#machine-tuning-constants)
- [System Architecture](#system-architecture)
- [State Machine](#state-machine)
- [Web Interface](#web-interface)
- [Full Source Code](#full-source-code)

---

## Pin Summary

| GPIO | Connected To | Notes |
|------|-------------|-------|
| 13 | Servo (gate) | Controls drop gate |
| 16 | Rack & Pinion DIR | Bin direction |
| 17 | Rack & Pinion STEP | Bin step pulses |
| 18 | Conveyor DIR | Belt direction |
| 19 | Conveyor STEP | Belt step pulses |
| 21 | Relay (DC feeder motor) | Active LOW |
| 23 | IR Sensor | Object detection at sorter |
| 25 | SN04 Metal Detector | LOW = metal present |

---

## Machine Tuning Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `FEED_DELAY` | 250 ms | DC motor ON duration (one item feed) |
| `IR_WAIT_DELAY` | 2000 ms | Settle time after IR trigger |
| `GATE_OPEN_TIME` | 3000 ms | How long gate stays open |
| `GATE_CLOSE_TIME` | 1000 ms | Pause after gate closes |
| `COOLDOWN_DELAY` | 2000 ms | Wait before next cycle begins |
| `BIN_STEPS` | 400 steps | Travel distance left or right |
| `BIN_STEP_US` | 2200 µs | Bin stepper pulse period |
| `CONV_STEP_US` | 1800 µs | Conveyor stepper pulse period |

---

## System Architecture

```
┌─────────────┐     Wi-Fi AP      ┌──────────────┐
│   Browser   │ ◄────────────────► │    ESP32     │
│  Dashboard  │   192.168.4.1      │  Web Server  │
└─────────────┘                    └──────┬───────┘
                                          │
              ┌───────────────────────────┼────────────────────────┐
              │                           │                        │
       ┌──────▼──────┐           ┌────────▼───────┐       ┌───────▼──────┐
       │  DC Motor   │           │  Conveyor Belt │       │  Bin Stepper │
       │  (Relay)    │           │  (DRV8825)     │       │  (DRV8825)   │
       └─────────────┘           └────────┬───────┘       └──────────────┘
                                          │
                              ┌───────────▼──────────┐
                              │   IR + SN04 Sensors  │
                              └───────────┬──────────┘
                                          │
                                  ┌───────▼──────┐
                                  │  Gate Servo  │
                                  └──────────────┘
```

---

## State Machine

The firmware uses a **non-blocking state machine** so the web server stays responsive throughout the sorting cycle.

```
         ┌─────────┐
    ─────►  IDLE   ◄────────────────────────────────────────┐
         └────┬────┘  (machineRunning = false)               │
              │ START pressed                                 │
              ▼                                               │
         ┌─────────┐                                         │
         │ FEEDING │  Relay ON → DC motor feeds one item     │
         └────┬────┘                                         │
              │ FEED_DELAY elapsed                            │
              ▼                                               │
        ┌──────────┐                                         │
        │DETECTING │  Relay OFF                               │
        └────┬─────┘                                         │
             │ immediately                                    │
             ▼                                                │
        ┌──────────┐                                         │
        │CONVEYING │  Conveyor runs; poll IR sensor           │
        └────┬─────┘                                         │
             │ IR_PIN == LOW (object at sort position)        │
             │ SN04 read ×10 → isMetal flag set               │
             ▼                                                │
        ┌─────────┐                                          │
        │ WAITING │  IR_WAIT_DELAY (object settles)           │
        └────┬────┘                                          │
             │                                               │
             ▼                                               │
        ┌─────────┐                                          │
        │ SORTING │  moveBin() LEFT (metal) or RIGHT (non)   │
        └────┬────┘                                          │
             │                                               │
             ▼                                               │
        ┌──────────┐                                         │
        │ DROPPING │  Servo → 0° (open); increment counter   │
        └────┬─────┘                                         │
             │                                               │
             ▼                                               │
        ┌─────────┐                                          │
        │ CLOSING │  GATE_OPEN_TIME elapsed → Servo → 90°    │
        └────┬────┘                                          │
             │                                               │
             ▼                                               │
        ┌───────────┐                                        │
        │ RETURNING │  GATE_CLOSE_TIME → moveBin() home      │
        └─────┬─────┘                                        │
              │                                              │
              ▼                                              │
        ┌──────────┐                                         │
        │ COOLDOWN │  COOLDOWN_DELAY ──────────────────────► │
        └──────────┘  (loops if machineRunning = true)
```

> **Note:** `moveBin()` is the only blocking call. It calls `server.handleClient()` every 50 steps to keep the web server alive during movement.

---

## Web Interface

The ESP32 hosts its own Wi-Fi hotspot:

| Setting | Value |
|---------|-------|
| **SSID** | `SortingMachine` |
| **Password** | `12345678` |
| **Dashboard URL** | `http://192.168.4.1` |

### API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Serves the HTML dashboard |
| `/status` | GET | Returns JSON with live counts and state |
| `/cmd?action=start` | GET | Starts the machine |
| `/cmd?action=stop` | GET | Stops and resets actuators |
| `/cmd?action=reset` | GET | Zeroes counters and stops |

### `/status` Response Format

```json
{
  "status": "Conveying to sorter...",
  "state": "CONVEYING",
  "metal": 4,
  "nonmetal": 7,
  "total": 11,
  "running": true,
  "lastDetected": "metal"
}
```

---

## Full Source Code

```cpp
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
const char* AP_SSID = "SortingMachine";
const char* AP_PASS = "12345678";

// ── Pin Definitions ───────────────────────────────────────
#define SERVO_PIN   13
#define BIN_STEP    17
#define BIN_DIR     16
#define CONV_STEP   19
#define CONV_DIR    18
#define RELAY_PIN   21
#define IR_PIN      23
#define SN04_PIN    25

// ── Machine Tuning ────────────────────────────────────────
#define FEED_DELAY       250
#define IR_WAIT_DELAY    2000
#define GATE_OPEN_TIME   3000
#define GATE_CLOSE_TIME  1000
#define COOLDOWN_DELAY   2000
#define BIN_STEPS        400
#define BIN_STEP_US      2200
#define CONV_STEP_US     1800

// ── Objects & Variables ───────────────────────────────────
WebServer server(80);
Servo gateServo;

int  metalCount     = 0;
int  nonMetalCount  = 0;
bool isMetal        = false;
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
    if (i % 50 == 0) server.handleClient();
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
  body { font-family: Arial; text-align: center; background: #111; color: white; margin: 20px; }
  .card { background: #222; padding: 15px; margin: 10px; border-radius: 10px; }
  button { width: 120px; height: 50px; margin: 5px; font-size: 18px; }
  .start { background: green;  color: white; }
  .stop  { background: red;    color: white; }
  .reset { background: orange; color: black; }
</style>
</head>
<body>

<h1>Sorting Machine</h1>

<div class="card">
  <button class="start" onclick="sendCmd('start')">START</button>
  <button class="stop"  onclick="sendCmd('stop')">STOP</button>
  <button class="reset" onclick="sendCmd('reset')">RESET</button>
</div>

<div class="card"><h2>Status</h2><p id="status">Loading...</p></div>
<div class="card"><h2>Metal Count</h2><h1 id="metal">0</h1></div>
<div class="card"><h2>Non-Metal Count</h2><h1 id="nonmetal">0</h1></div>
<div class="card"><h2>Total Count</h2><h1 id="total">0</h1></div>
<div class="card"><h2>Last Detected</h2><h1 id="detected">None</h1></div>

<script>
  function sendCmd(cmd) { fetch('/cmd?action=' + cmd); }

  function updateData() {
    fetch('/status')
      .then(r => r.json())
      .then(data => {
        document.getElementById('status').innerHTML   = data.status;
        document.getElementById('metal').innerHTML    = data.metal;
        document.getElementById('nonmetal').innerHTML = data.nonmetal;
        document.getElementById('total').innerHTML    = data.total;
        document.getElementById('detected').innerHTML = data.lastDetected;
      });
  }

  setInterval(updateData, 500);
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
  switch (s) {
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
  json += "\"status\":\""       + statusMessage + "\",";
  json += "\"state\":\""        + getStateName(currentState) + "\",";
  json += "\"metal\":"          + String(metalCount) + ",";
  json += "\"nonmetal\":"       + String(nonMetalCount) + ",";
  json += "\"total\":"          + String(metalCount + nonMetalCount) + ",";
  json += "\"running\":"        + String(machineRunning ? "true" : "false") + ",";
  json += "\"lastDetected\":\"" + lastDetected + "\"";
  json += "}";
  server.send(200, "application/json", json);
}

void handleCmd() {
  String action = server.arg("action");
  if (action == "start" && !machineRunning) {
    machineRunning = true;
    currentState   = FEEDING;
    lastDetected   = "none";
    statusMessage  = "Starting machine...";
    digitalWrite(CONV_DIR, HIGH);
  } else if (action == "stop") {
    machineRunning = false;
    currentState   = IDLE;
    statusMessage  = "Stopped";
    lastDetected   = "none";
    digitalWrite(RELAY_PIN, HIGH);
    gateServo.write(90);
  } else if (action == "reset") {
    machineRunning = false;
    currentState   = IDLE;
    metalCount     = 0;
    nonMetalCount  = 0;
    lastDetected   = "none";
    statusMessage  = "Reset - Press START";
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
      digitalWrite(RELAY_PIN, LOW);
      stateTimer   = millis();
      currentState = DETECTING;
      break;

    case DETECTING:
      if (millis() - stateTimer >= FEED_DELAY) {
        digitalWrite(RELAY_PIN, HIGH);
        currentState = CONVEYING;
      }
      break;

    case CONVEYING:
      statusMessage = "Conveying to sorter...";
      if (digitalRead(IR_PIN) == LOW) {
        bool metalDetected = false;
        for (int i = 0; i < 10; i++) {
          if (digitalRead(SN04_PIN) == LOW) metalDetected = true;
          delay(2);
        }
        isMetal      = metalDetected;
        lastDetected = isMetal ? "metal" : "nonmetal";
        Serial.println(isMetal ? "METAL DETECTED" : "NON-METAL DETECTED");
        stateTimer   = millis();
        currentState = WAITING;
        statusMessage = "Object at sorting position...";
      }
      break;

    case WAITING:
      if (millis() - stateTimer >= IR_WAIT_DELAY) currentState = SORTING;
      break;

    case SORTING:
      statusMessage = isMetal ? "Moving LEFT (metal)..." : "Moving RIGHT (non-metal)...";
      moveBin(BIN_STEPS, isMetal ? false : true);
      currentState = DROPPING;
      break;

    case DROPPING:
      statusMessage = "Dropping item...";
      gateServo.write(0);
      if (isMetal) metalCount++;
      else         nonMetalCount++;
      stateTimer   = millis();
      currentState = CLOSING;
      break;

    case CLOSING:
      if (millis() - stateTimer >= GATE_OPEN_TIME) {
        gateServo.write(90);
        stateTimer   = millis();
        currentState = RETURNING;
        statusMessage = "Returning bin to home...";
      }
      break;

    case RETURNING:
      if (millis() - stateTimer >= GATE_CLOSE_TIME) {
        moveBin(BIN_STEPS, isMetal ? true : false);
        stateTimer   = millis();
        currentState = COOLDOWN;
      }
      break;

    case COOLDOWN:
      statusMessage = "Ready for next item...";
      if (millis() - stateTimer >= COOLDOWN_DELAY)
        currentState = machineRunning ? FEEDING : IDLE;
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

  digitalWrite(RELAY_PIN, HIGH);
  digitalWrite(CONV_DIR,  HIGH);

  gateServo.attach(SERVO_PIN);
  gateServo.write(90);

  WiFi.softAP(AP_SSID, AP_PASS);
  IPAddress IP = WiFi.softAPIP();

  Serial.println("\n✅ Hotspot Started!");
  Serial.print("📶 Connect to WiFi: "); Serial.println(AP_SSID);
  Serial.print("🔑 Password: ");        Serial.println(AP_PASS);
  Serial.print("📱 Open browser: http://"); Serial.println(IP);

  server.on("/",       handleRoot);
  server.on("/status", handleStatus);
  server.on("/cmd",    handleCmd);
  server.begin();

  Serial.println("🌐 Web server started!");
}

// ── Loop ──────────────────────────────────────────────────
void loop() {
  server.handleClient();
  if (machineRunning) runConveyorStep();
  runStateMachine();
}
```

---

*Last updated: June 2026*
