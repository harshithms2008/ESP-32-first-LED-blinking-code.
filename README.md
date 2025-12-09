# ESP-32-first-LED-blinking-code.
This code contains the code to blink the in build led of pin 2 of the ESP 32.


// This code is to blink the in build led on and off.
int ledPin = 2;                  // Defining the led.
void setup() {
  pinMode(ledPin, OUTPUT);       // Decleraging the led pin as output.
}
void loop() {                    // Code written to run it always
  digitalWrite(ledPin, HIGH);    // to make led on
  delay(500);                    // wait for 0.5 sec
  digitalWrite(ledPin, LOW);     // to make led off
  delay(500);                    // wait for 0.5 sec
}
