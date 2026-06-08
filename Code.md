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

// ── Conveyor Step ─────────────────────────────────────────
unsigned long lastConvStep = 0;

void runConveyorStep() {
  if (micros() - lastConvStep >= (unsigned long)(CONV_STEP_US * 2)) {
    digitalWrite(CONV_STEP, HIGH);
    delayMicroseconds(CONV_STEP_US);
    digitalWrite(CONV_STEP, LOW);
    lastConvStep = micros();
  }
}

// ── Bin Movement ──────────────────────────────────────────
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