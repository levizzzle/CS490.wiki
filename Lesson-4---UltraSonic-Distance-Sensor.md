'''python

//Libraries
#include <LiquidCrystal_I2C.h>
#include <HCSR04.h>

//Constants
int triggerPin = 12; //Set trigger pin
int echoPin = 11; //Set echo pin
int buzzerPin = 13; //Set buzzer pin
int ledPin = 10; //Set LED pin
LiquidCrystal_I2C lcd(0x27, 2, 1, 0, 4, 5, 6, 7, 3, POSITIVE); //LCD screen configuration
UltraSonicDistanceSensor distanceSensor(triggerPin, echoPin); //Initialize UltraSonic Distance Senor with

//Variables
double distance;

void setup()
{
  //Set pins for ouput
  pinMode(buzzerPin,OUTPUT);
  pinMode(ledPin,OUTPUT);
  
  //Initialize Serial, LCD monitor, clear screen
  Serial.begin(9600);
  lcd.begin(16,2); 
  lcd.clear(); 
}

void loop()
{
    distance = distanceSensor.measureDistanceCm(); //Set distance variable to sensor reading
    Serial.println(distance); //Print distance to serial
    
    if(distance < 7){ //If distance is less than 7 centimeters
        lcd.clear(); //Clear screen
        lcd.print("TOO CLOSE: "); //Print "TOO CLOSE: " to LCD
        lcd.print(distance); //Print distance to LCD
        digitalWrite(buzzerPin, HIGH); //turn on buzzer
        digitalWrite(ledPin, HIGH); //turn on LED
        delay(1000); //Wait for 1 second
        digitalWrite(buzzerPin, LOW); //turn off buzzer
        digitalWrite(ledPin, LOW); //turn off LED
        delay(1000); //Wait for 1 second
    }
    else{
        lcd.clear(); //Clear screen
        lcd.print("Value: "); //Print "Value: " to LCD
        lcd.print(distance); //Print distance to LCD
        delay(1000); //Wait for 1 scond
    }
}

'''