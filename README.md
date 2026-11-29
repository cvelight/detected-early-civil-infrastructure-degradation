# detected-early-civil-infrastructure-degradation

Electronic Components Course work

below are screenshots of the work

<img width="1723" height="818" alt="IMAGE 2026-11-29 15:36:56" src="https://github.com/user-attachments/assets/e06bf5ac-be69-414a-8137-9b7d1b8942d0" />



https://github.com/user-attachments/assets/3a68ef74-c1cc-46c9-b43c-bc75185c7238

When the simulation starts in Wokwi, the Arduino Uno continuously monitors two pushbuttons while tracking the structure’s vibration level (pulses) and overall condition (health, starting at 100%). Pressing the red Vibration button simulates a structural vibration event, which increases pulses by 1 and reduces health by 10%, while an internal millis() timer automatically decreases pulses by 1 every five seconds to model gradual dissipation of transient loads. As vibration events accumulate, the system transitions across three operating states: in NORMAL mode (pulses < 3 and health > 70%), the LED and buzzer stay off; in EARLY_DEGRADATION (pulses >= 3 or health <= 70%), the LED blinks slowly without sound as an early inspection warning; and in CRITICAL (pulses >= 6 or health <= 30%), the LED flashes rapidly and the buzzer sounds an 1800 Hz alarm. Throughout operation, live status readings are printed every second to the Serial Monitor, and pressing the blue Reset button silences the buzzer, resets pulses to 0, and restores health back to 100%.

The main purpose of my project is to develop a vibration monitoring system that can detect unusual vibrations in structures such as bridges, buildings, and other civil infrastructure. Excessive or abnormal vibrations may indicate structural problems, material fatigue, or potential damage.
The system uses an Arduino microcontroller to process sensor input and provides visual and audio warnings when vibration levels exceed a predefined threshold.
Below is a detailed explanation of each component and why it is included in the project.

<img width="1170" height="845" alt="IMAGE 2026-11-21 20:05:43" src="https://github.com/user-attachments/assets/568442f1-ddc0-439e-ae6d-720193cbcbf3" />

The main component is the Arduino Uno R3, which acts as the brain of the system. It receives signals from the vibration sensor, processes the data, and controls the other components according to the programmed instructions.

<img width="1024" height="388" alt="IMAGE 2026-11-21 20:15:23" src="https://github.com/user-attachments/assets/f52f080e-c1c5-4725-88eb-53cd5c00fa45" />

The SW-420 vibration sensor is responsible for detecting mechanical vibrations and movements. It sends digital signals to the Arduino whenever vibration is detected. The Arduino analyzes the number of vibration events within a specific period and compares the results with a predefined threshold. This allows the system to distinguish between normal and potentially abnormal vibration activity.

<img width="600" height="600" alt="IMAGE 2026-11-21 20:10:20" src="https://github.com/user-attachments/assets/ce2ce217-32ff-40aa-92d4-e61a5c0fc953" />


The project also includes two LEDs: a green LED and a red LED. The green LED indicates normal operating conditions when vibration activity remains below the established threshold. The red LED indicates a warning condition when excessive vibration is detected. These visual indicators make it easier to understand the system’s status.

<img width="640" height="363" alt="IMAGE 2026-11-21 20:11:23" src="https://github.com/user-attachments/assets/1ac53f28-9507-43de-b809-3aed684020aa" />


A piezo buzzer is included as an additional warning component. It produces an audible alarm when the vibration level exceeds the predefined limit. This is useful because it attracts attention even when someone is not directly looking at the monitoring system.

<img width="1408" height="768" alt="IMAGE 2026-11-21 20:12:18" src="https://github.com/user-attachments/assets/bfb842eb-b408-4b61-a114-719439a273d5" />

Resistors (220–330 ohms) are used to limit the electrical current flowing through the LEDs and protect them from damage. A breadboard is used to assemble the circuit without soldering, making connections easier to modify and test. Finally, jumper wires connect all electronic components and provide the necessary electrical connections between the Arduino, sensor, LEDs, and buzzer.


All components work together as one monitoring system. The sensor detects vibrations, the Arduino processes the signals, and the LEDs and buzzer communicate the system’s status. The prototype demonstrates how microcontrollers and electronic sensors can be used for basic structural health monitoring and early warning applications.

The project is designed as a simplified prototype and does not directly diagnose structural damage. Instead, it identifies unusual vibration activity that may require further inspection.


COURSE WORK PDF
[Uploading Document 2 (4).pdf…]() 




<img width="1413" height="1000" alt="IMAGE 2026-11-18 15:49:25" src="https://github.com/user-attachments/assets/93b8def1-7d5a-4183-b973-95e1f2745855" />

In conclusion, the Structural Vibration Health Tracker demonstrates how electronic components, sensors, and microcontrollers can be combined to create a basic structural monitoring system. The project successfully illustrates the principle of detecting unusual vibrations and generating visual and audio warnings. By using an Arduino Uno, a vibration sensor, LEDs, and a buzzer, the system provides a simple way to monitor vibration activity and identify potentially abnormal conditions.

This project helped develop a better understanding of electronics, circuit connections, programming, and the practical applications of robotics in civil engineering. Although the prototype has certain limitations and cannot independently determine the actual condition of a building or bridge, it demonstrates the potential of automated monitoring systems. In the future, the project could be improved by using more accurate sensors, collecting real-time data, adding wireless communication, and implementing data analysis to make structural monitoring more reliable and effective.

const int vibPin = 2;
const int resetPin = 3;
const int buzzerPin = 8;
const int ledPin = 9;

int pulses = 0;
int health = 100;
bool muted = false;

unsigned long lastDecay = 0;
unsigned long lastPrint = 0;

void setup() {
  Serial.begin(9600);
  pinMode(vibPin, INPUT_PULLUP);
  pinMode(resetPin, INPUT_PULLUP);
  pinMode(buzzerPin, OUTPUT);
  pinMode(ledPin, OUTPUT);
}

void loop() {
  unsigned long now = millis();

  if (digitalRead(vibPin) == LOW) {
    pulses++;
    health = max(0, health - 10);
    muted = false;
    delay(250);
  }

  if (digitalRead(resetPin) == LOW) {
    muted = true;
    pulses = 0;
    health = 100;
    noTone(buzzerPin);
    digitalWrite(ledPin, LOW);
    delay(250);
  }

  if (now - lastDecay >= 5000) {
    lastDecay = now;
    if (pulses > 0) pulses--;
  }

  if (pulses >= 6 || health <= 30) {
    digitalWrite(ledPin, (now / 150) % 2);
    if (!muted) tone(buzzerPin, 1800);
    else noTone(buzzerPin);
  } else if (pulses >= 3 || health <= 70) {
    noTone(buzzerPin);
    digitalWrite(ledPin, (now / 500) % 2);
  } else {
    noTone(buzzerPin);
    digitalWrite(ledPin, LOW);
  }

  if (now - lastPrint >= 1000) {
    lastPrint = now;
    Serial.print("Pulses: ");
    Serial.print(pulses);
    Serial.print(" | Health: ");
    Serial.print(health);
    Serial.print("% | Status: ");
    if (pulses >= 6 || health <= 30) Serial.println("CRITICAL");
    else if (pulses >= 3 || health <= 70) Serial.println("EARLY_DEGRADATION");
    else Serial.println("NORMAL");
  }
}


{
  "version": 1,
  "author": "SHM",
  "editor": "wokwi",
  "parts": [
    { "type": "wokwi-arduino-uno", "id": "uno", "top": 0, "left": 0, "attrs": {} },
    { "type": "wokwi-pushbutton", "id": "btn1", "top": -10, "left": 320, "attrs": { "color": "red", "label": "Vibration" } },
    { "type": "wokwi-pushbutton", "id": "btn2", "top": -10, "left": 450, "attrs": { "color": "blue", "label": "Reset" } },
    { "type": "wokwi-buzzer", "id": "bz1", "top": 120, "left": 320, "attrs": { "volume": "0.5" } },
    { "type": "wokwi-led", "id": "led1", "top": 120, "left": 460, "attrs": { "color": "red" } },
    { "type": "wokwi-resistor", "id": "r1", "top": 165, "left": 390, "attrs": { "value": "220" } }
  ],
  "connections": [
    [ "btn1:1.l", "uno:2", "green", [] ],
    [ "btn1:2.l", "uno:GND.1", "black", [] ],
    [ "btn2:1.l", "uno:3", "blue", [] ],
    [ "btn2:2.l", "uno:GND.1", "black", [] ],
    [ "uno:8", "bz1:1", "orange", [] ],
    [ "bz1:2", "uno:GND.2", "black", [] ],
    [ "uno:9", "r1:1", "red", [] ],
    [ "r1:2", "led1:A", "red", [] ],
    [ "led1:C", "uno:GND.2", "black", [] ]
  ],
  "dependencies": {}
}


The project is split into two parts because a Wokwi simulation requires both firmware logic and hardware circuit layout, and each belongs to a separate file:

Purpose of the code (sketch.ino): It implements a Structural Health Monitoring (SHM) prototype for civil infrastructure, tracking accumulated vibration events (pulses) and a condition score (health, from 100% down to 0%) rather than reacting only to a single shock. Based on these values, it transitions between NORMAL, EARLY_DEGRADATION (pulses >= 3 or health <= 70, blinking the LED as a pre-critical warning), and CRITICAL (pulses >= 6 or health <= 30, fast LED blinking and an 1800 Hz buzzer alarm unless muted), while using millis() timers to slowly decay pulses every 5 seconds, print 1-second Serial Monitor telemetry, and handle the reset button.

Why there are two codes / two files: sketch.ino is C++ firmware that runs on the Arduino microcontroller, whereas diagram.json is a JSON circuit description that defines the virtual components (Arduino Uno, buttons, buzzer, LED, resistor) and their wire connections on the Wokwi canvas. Mixing JSON into sketch.ino causes a compilation error because the C++ compiler cannot parse JSON syntax, so keeping them in sketch.ino and diagram.json separates microcontroller behavior from physical wiring.
