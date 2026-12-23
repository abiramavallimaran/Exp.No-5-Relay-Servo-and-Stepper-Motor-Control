
# Relay, Servo and Stepper Motor Control

## Aim
To control common automation actuators safely using microcontrollers.

## Learning Objectives
- Understand actuator drivers.
- Operate a relay module.
- Control a servo by angle.
- Sequence a stepper motor.

## Required Components / Software
- Arduino/ESP32
- 1-channel relay module
- SG90 servo
- 28BYJ-48 + ULN2003 driver
- Separate motor supply as required

## Theory
Actuators often need more current than a GPIO can provide. Relay modules and motor-driver boards provide the necessary interface. A servo is usually commanded by angle/PWM, while a stepper motor is driven through a dedicated sequence or driver. The experiment emphasizes electrical isolation, common reference and external power where required.

## Connection / Tag Table

| Point | Connection | Purpose |
|---|---|---|
| Relay IN | D7 / GPIO 16 → relay IN | Do not drive relay coil directly |
| Servo signal | D9 / GPIO 18 → servo signal | PWM/timer |
| Stepper IN1-IN4 | D2-D5 → ULN2003 IN1-IN4 | ULN2003 drives motor coils |
| Separate supply | Motor supply → 28BYJ-48 driver supply | Power |
| Driver GND | Driver GND and controller GND | Common reference as required |

## Procedure

Follow driver/module wiring.

1. Test the relay using an LED load before any external load.
2. Sweep the servo between 0 and 180 degrees.
3. Rotate the stepper 100 steps clockwise and 100 steps counter-clockwise.
4. Add a push button that starts the sequence.

## Program / Logic

```cpp
// Combined actuator demonstration - Arduino

#include <Servo.h>
#include <Stepper.h>

const int RELAY = 7;
const int BUTTON = 6;

Servo gate;

const int stepsPerRev = 2048;
Stepper motor(stepsPerRev, 2, 4, 3, 5);

void setup() {
  pinMode(RELAY, OUTPUT);
  pinMode(BUTTON, INPUT_PULLUP);

  gate.attach(9);
  gate.write(0);

  motor.setSpeed(10);
}

void loop() {
  if (digitalRead(BUTTON) == LOW) {
    digitalWrite(RELAY, HIGH);  // Check if your relay module is active LOW

    gate.write(90);
    motor.step(256);

    delay(1000);

    motor.step(-256);
    gate.write(0);

    digitalWrite(RELAY, LOW);
    delay(500);
  }
}
```

## Expected Output

Button press → relay changes state → servo moves to 90 degrees → stepper moves → returns to home state.

## Output
<img width="902" height="767" alt="Screenshot 2026-12-18 200911" src="https://github.com/user-attachments/assets/a9ba97e0-6839-4f1d-a073-b6a90df9f2b4" />


## Result
The relay, servo and stepper motor are controlled using appropriate driver interfaces.
