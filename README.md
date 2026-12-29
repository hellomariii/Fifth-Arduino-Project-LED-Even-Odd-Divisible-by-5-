# Fifth-Arduino-Project-LED-Even-Odd-Divisible-by-5-
Getting back into hardware!

## Date
12/29/26

## Workflow/Breadboard
Same board set up as project 4

## Description 
Odd- RLED
Even- GLED
Divisible by 5- YLED
YLED takes priority over GLED or RLED
1-50 button press range and 51st press is the reset

## Code
```cpp

const int buttonPin = 2;
const int redLedPin = 9;
const int yellowLedPin = 10;
const int greenLedPin = 4;

int pressCount = 0;

int buttonState = HIGH;
int lastReading = HIGH;

unsigned long lastDebounceTime = 0;
const unsigned long debounceDelay = 50;

void setup() {
  pinMode(buttonPin, INPUT_PULLUP);

  pinMode(redLedPin, OUTPUT);
  pinMode(yellowLedPin, OUTPUT);
  pinMode(greenLedPin, OUTPUT);

  digitalWrite(redLedPin, LOW);
  digitalWrite(yellowLedPin, LOW);
  digitalWrite(greenLedPin, LOW);
}

void loop() {
  int reading = digitalRead(buttonPin);

  if (reading != lastReading) {
    lastDebounceTime = millis();
  }

  if (millis() - lastDebounceTime >= debounceDelay) {
    if (reading != buttonState) {
      buttonState = reading;

      if (buttonState == LOW) {
        pressCount++;

        if (pressCount > 50) {
          pressCount = 0;
        }

        if (pressCount == 0) {
          digitalWrite(redLedPin, LOW);
          digitalWrite(yellowLedPin, LOW);
          digitalWrite(greenLedPin, LOW);
        }
        else if (pressCount % 5 == 0) {
          digitalWrite(redLedPin, LOW);
          digitalWrite(yellowLedPin, HIGH);
          digitalWrite(greenLedPin, LOW);
        }
        else if (pressCount % 2 == 0) {
          digitalWrite(redLedPin, LOW);
          digitalWrite(yellowLedPin, LOW);
          digitalWrite(greenLedPin, HIGH);
        }
        else {
          digitalWrite(redLedPin, HIGH);
          digitalWrite(yellowLedPin, LOW);
          digitalWrite(greenLedPin, LOW);
        }
      }
    }
  }

  lastReading = reading;
}

