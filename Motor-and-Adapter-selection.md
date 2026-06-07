# 1. Rack and Pinion Torque Calculation

## Objective

To determine the torque required for the rack-and-pinion mechanism and verify the suitability of the selected NEMA 17 stepper motor.

---

## Given Data

### Load

- Main object mass = 250 g
- Payload inside hollow box = 30 g

### Hollow Foam Board Box

Outer dimensions:

$$
4cm \times 4cm \times 4cm
$$

Thickness:

$$
5mm = 0.5cm
$$

Inner dimensions:

$$
3cm \times 3cm \times 3cm
$$

### Volume of Foam Material

$$
V = (4 \times 4 \times 4) - (3 \times 3 \times 3)
$$

$$
V = 64 - 27
$$

$$
V = 37cm^3
$$

Foam board density:

$$
\rho = 1g/cm^3
$$

Box Mass:

$$
m = \rho V
$$

$$
m = 1 \times 37
$$

$$
m = 37g
$$

---

## Total Moving Mass

$$
m = 250 + 30 + 37
$$

$$
m = 317g
$$

$$
m = 0.317kg
$$

---

## Pinion Dimensions

- Material: Nylon
- Number of Teeth: 25
- Diameter: 40 mm

Radius:

$$
r = \frac{40}{2}
$$

$$
r = 20mm = 0.02m
$$

---

## Gravitational Acceleration

$$
g = 9.81m/s^2
$$

---

## Step 1: Calculate Load Force

$$
F = mg
$$

$$
F = 0.317 \times 9.81
$$

$$
F = 3.11N
$$

---

## Step 2: Calculate Required Torque

$$
T = Fr
$$

$$
T = 3.11 \times 0.02
$$

$$
T = 0.0622N-m
$$

---

## Step 3: Convert Torque to kg-cm

$$
1N-m = 10.1972kg-cm
$$

$$
T = 0.0622 \times 10.1972
$$

$$
T = 0.634kg-cm
$$

---

## Step 4: Apply Safety Factor

Safety Factor:

$$
SF = 3
$$

$$
T = 0.634 \times 3
$$

$$
T = 1.90kg-cm
$$

### Final Design Torque

**1.90 kg-cm**

---

# NEMA 17 Motor Selection

Selected Motor:

**NEMA 17 Stepper Motor**

Holding Torque:

**4.2 kg-cm**

---

## Torque Verification

$$
Factor\;of\;Safety = \frac{4.2}{1.90}
$$

$$
Factor\;of\;Safety = 2.21
$$

---

## Reason for Selecting the NEMA 17 Stepper Motor

A NEMA 17 stepper motor with a holding torque of **4.2 kg-cm** was selected because it provides both sufficient torque and precise motion control.

### Precise Stopping Control

The sorting machine requires the rack to stop at specific positions for loading and unloading the object. A stepper motor moves in fixed angular steps, allowing the rack to stop accurately at predetermined locations without overshooting.

### Precise Speed Control

The speed of the stepper motor can be controlled by adjusting the pulse frequency from the DRV8825 driver. This enables smooth and controlled movement of the rack, preventing sudden jerks that could affect the sorting process.

### Adequate Torque

Required Design Torque:

**1.90 kg-cm**

Available Motor Torque:

**4.2 kg-cm**

The available torque is more than twice the required torque, ensuring reliable operation.

### Repeatable Positioning

Each motor step corresponds to a fixed angular displacement. As a result, the rack returns to the same position during every cycle, improving sorting accuracy.

### DRV8825 Compatibility

The motor is fully compatible with the DRV8825 driver. Microstepping support provides:

- Improved positioning accuracy
- Smoother motion
- Reduced vibration
- Reduced mechanical stress

### Current Limiting

The DRV8825 driver current limit was adjusted to:

$$
I = 0.5A
$$

This reduces:

- Excessive torque
- Motor heating
- Power consumption

while still providing sufficient torque for the required load.

### Conclusion

The NEMA 17 stepper motor was selected because it offers:

- Precise stopping capability
- Accurate speed control
- Sufficient torque
- High repeatability
- Smooth operation with the DRV8825 driver
- Reduced power consumption through current limiting

The motor provides a factor of safety of approximately **2.21**, making it suitable for the rack-and-pinion sorting mechanism.

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Power Supply Selection Calculation</h1><h2>Objective</h2><p>To determine the electrical power requirements of the metal and non-metal sorting machine and justify the selection of a <strong>12 V, 2.33 A DC adapter</strong>.</p><hr><h1>Components Used</h1>
Component | Quantity
-- | --
NEMA 17 Stepper Motor | 2
DRV8825 Stepper Driver | 2
SG90 Servo Motor | 1
SN04-N Inductive Sensor | 1
12 V DC Geared Motor | 1
ESP32 Development Board | 1

<hr><h1>1. NEMA 17 Stepper Motors</h1><p>The system uses two NEMA 17 stepper motors:</p><ul><li><p>Rack and Pinion Mechanism</p></li><li><p>Conveyor Mechanism</p></li></ul><p>To reduce unnecessary torque, heat generation, and power consumption, the current limit of each DRV8825 driver was adjusted to:</p><p>$$<br>I = 0.5A<br>$$</p><p>Current required by two stepper motors:</p><p>$$<br>I = 2 \times 0.5<br>$$</p><p>$$<br>I = 1.0A<br>$$</p><p>Power consumed:</p><p>$$<br>P = VI<br>$$</p><p>$$<br>P = 12 \times 1.0<br>$$</p><p>$$<br>P = 12W<br>$$</p><hr><h1>2. Conveyor DC Motor</h1><p>A 12 V DC geared motor is used to drive the feeder mechanism.</p><p>Assumed operating current:</p><p>$$<br>I = 0.5A<br>$$</p><p>Power consumed:</p><p>$$<br>P = VI<br>$$</p><p>$$<br>P = 12 \times 0.5<br>$$</p><p>$$<br>P = 6W<br>$$</p><hr><h1>3. SG90 Servo Motor</h1><p>The SG90 servo motor is used to divert objects into the correct collection bin.</p><p>Typical operating current under load:</p><p>$$<br>I = 0.65A<br>$$</p><p>Operating voltage:</p><p>$$<br>V = 5V<br>$$</p><p>Power consumed:</p><p>$$<br>P = VI<br>$$</p><p>$$<br>P = 5 \times 0.65<br>$$</p><p>$$<br>P = 3.25W<br>$$</p><hr><h1>4. SN04-N Inductive Sensor</h1><p>The SN04-N inductive proximity sensor is used to detect metallic objects.</p><p>Typical operating current:</p><p>$$<br>I = 0.015A<br>$$</p><p>Power consumed:</p><p>$$<br>P = VI<br>$$</p><p>$$<br>P = 12 \times 0.015<br>$$</p><p>$$<br>P = 0.18W<br>$$</p><hr><h1>5. ESP32 Controller</h1><p>The ESP32 is used for motor control, sensor interfacing, and communication.</p><p>Typical operating current:</p><p>$$<br>I = 0.24A<br>$$</p><p>Operating voltage:</p><p>$$<br>V = 5V<br>$$</p><p>Power consumed:</p><p>$$<br>P = VI<br>$$</p><p>$$<br>P = 5 \times 0.24<br>$$</p><p>$$<br>P = 1.2W<br>$$</p><hr><h1>Total Current Requirement</h1><p>Total current drawn by all components:</p><p>$$<br>I = 1.0 + 0.5 + 0.65 + 0.015 + 0.24<br>$$</p><p>$$<br>I = 2.405A<br>$$</p><p>Therefore,</p><p><strong>Maximum Estimated Current = 2.41 A</strong></p><hr><h1>Practical Operating Current</h1><p>The above value represents the theoretical maximum current when:</p><ul><li><p>Both stepper motors are operating</p></li><li><p>The DC motor is running</p></li><li><p>The SG90 servo is under load</p></li><li><p>All electronics are active simultaneously</p></li></ul><p>In practice:</p><ul><li><p>The SG90 servo operates only for short durations.</p></li><li><p>The stepper motors are current-limited to 0.5 A.</p></li><li><p>The DC motor does not continuously operate at maximum load.</p></li><li><p>Not all actuators reach peak current simultaneously.</p></li></ul><p>Therefore, the average operating current is approximately:</p><p>$$<br>I = 1.7A \text{ to } 2.0A<br>$$</p><hr><h1>Adapter Selection</h1><p>Selected Adapter:</p><p><strong>12 V, 2.33 A DC Adapter</strong></p><p>Maximum current available:</p><p>$$<br>I = 2.33A<br>$$</p><p>Maximum power available:</p><p>$$<br>P = VI<br>$$</p><p>$$<br>P = 12 \times 2.33<br>$$</p><p>$$<br>P = 27.96W<br>$$</p><p>$$<br>P \approx 28W<br>$$</p><hr><h1>Verification</h1><p>Average Operating Current:</p><p>$$<br>I = 1.7A \text{ to } 2.0A<br>$$</p><p>Adapter Capacity:</p><p>$$<br>I = 2.33A<br>$$</p><p>Available Power:</p><p>$$<br>P = 28W<br>$$</p><p>The adapter provides sufficient current and power for normal operation of the sorting machine.</p><hr><h1>Reason for Selecting a 12 V, 2.33 A Adapter</h1><p>The adapter was selected because:</p><ul><li><p>It can supply up to 28 W of power.</p></li><li><p>It can support both NEMA 17 stepper motors operating at 0.5 A current limit.</p></li><li><p>It can power the DC geared motor, SG90 servo motor, SN04-N sensor, and ESP32 controller.</p></li><li><p>The average system current remains below the adapter's maximum current rating.</p></li><li><p>It provides a compact and economical power solution for the prototype.</p></li></ul><hr><h1>Conclusion</h1><p>The metal and non-metal sorting machine requires an average operating current of approximately <strong>1.7 A to 2.0 A</strong> during normal operation.</p><p>A <strong>12 V, 2.33 A DC adapter</strong> was selected because it can provide up to <strong>28 W</strong> of power, which is sufficient to operate:</p><ul><li><p>Two NEMA 17 stepper motors</p></li><li><p>One 12 V DC geared motor</p></li><li><p>One SG90 servo motor</p></li><li><p>One SN04-N inductive sensor</p></li><li><p>One ESP32 controller</p></li></ul><p>Therefore, the selected <strong>12 V, 2.33 A adapter</strong> is suitable for powering the complete sorting and counting machine prototype safely and reliably.</p></body></html><!--EndFragment-->
</body>
</html>
