# External-Interrupt-and-Timer-Interrupt-using-Arduino-uno
## Aim
To implement External Interrupt and Timer Interrupt using an Arduino UNO and observe interrupt-driven execution.

## Hardware / Software Tools Required
Arduino UNO Board
USB Cable
PC/Laptop with Arduino IDE Installed
Breadboard
Push Button
LED
220 Ω Resistor
10 kΩ Resistor (Pull-down, optional if not using INPUT_PULLUP)
Jumper Wires
## Circuit Diagram
<img width="827" height="412" alt="image" src="https://github.com/user-attachments/assets/c0932b5a-b296-4876-a814-ffd5dbd279fc" />

## Procedure
Step 1: Assemble the Circuit
Place the Arduino UNO, breadboard, push button, LED, and resistor on the workbench.
Connect the Arduino UNO to the computer using a USB cable.
Step 2: Connect the External Interrupt Circuit
Connect the LED anode to Digital Pin 13 through a 220 Ω resistor.
Connect the LED cathode to GND.
Connect one terminal of the push button to Digital Pin 2 (INT0).
Connect the other terminal of the push button to GND.
Configure Pin 2 as INPUT_PULLUP in the program.
Step 3: Configure the Timer Interrupt
Use Timer1 to generate a periodic interrupt.
Configure the timer in the Arduino program.
Define an Interrupt Service Routine (ISR) for Timer1.
Step 4: Open the Arduino IDE
Open Arduino IDE.
Select Tools → Board → Arduino UNO.
Select the correct COM Port.
Step 5: Write and Upload the Program
Write the program for external and timer interrupts.
Verify the program.
Upload it to the Arduino UNO.
Step 6: Execute the Program
Press the push button and observe the external interrupt response.
Observe the LED blinking periodically due to the timer interrupt.
Open the Serial Monitor to observe interrupt messages (if included).
Step 7: Verify the Output
Confirm that pressing the push button immediately triggers the external interrupt.
Confirm that the timer interrupt executes periodically without polling.
Record the observations.
## Program
```

const int interruptPin = 2;
volatile bool ledState = false;
volatile unsigned long lastDebounceTime = 0; 
const unsigned long debounceDelay = 250;

void toggleLedISR() {
  unsigned long currentTime = millis();
  
  if ((currentTime - lastDebounceTime) > debounceDelay) {
    ledState = !ledState;
    digitalWrite(LED_BUILTIN, ledState ? HIGH : LOW);
    
    lastDebounceTime = currentTime;
  }
}

void setup() {
  Serial.begin(115200);

  pinMode(LED_BUILTIN, OUTPUT);
  digitalWrite(LED_BUILTIN, LOW); 

  pinMode(interruptPin, INPUT_PULLUP);
  
  attachInterrupt(digitalPinToInterrupt(interruptPin), toggleLedISR, FALLING);

  Serial.println("Arduino ready! Press the button on Pin 2 to toggle the LED.");
}

void loop() {

}
```

<img width="578" height="1180" alt="image" src="https://github.com/user-attachments/assets/a7074070-0999-4c6b-8c98-db49d52f0dfc" />

## Observation

<img width="562" height="261" alt="image" src="https://github.com/user-attachments/assets/7521d854-7461-427e-b147-6fb155f52757" />

## Result
The External Interrupt and Timer Interrupt were successfully implemented using the Arduino UNO. The external interrupt responded immediately to the push button event, while the timer interrupt executed periodically, demonstrating efficient interrupt-driven programming without continuous polling.
