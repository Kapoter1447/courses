
**Ver2**
~~~~
/* ================ KOD FÖR KATAPULT DAVID =============== */

#include <Servo.h>

#include <Stepper.h>

  

// you can enable debug logging to Serial at 115200

//#define REMOTEXY__DEBUGLOG    

  

// RemoteXY select connection mode and include library

#define REMOTEXY_MODE__WIFI_POINT

  

#include <ESP8266WiFi.h>

  

// RemoteXY connection settings

#define REMOTEXY_WIFI_SSID "RemoteXY"

#define REMOTEXY_WIFI_PASSWORD "davidddd"

#define REMOTEXY_SERVER_PORT 6377

#define REMOTEXY_ACCESS_PASSWORD "davidddd"

  

#include <RemoteXY.h>

  

// RemoteXY GUI configuration  

#pragma pack(push, 1)  

uint8_t RemoteXY_CONF[] =   // 72 bytes

  { 255,5,0,0,0,65,0,19,0,0,0,68,97,118,105,100,0,247,2,106,

  200,200,84,1,1,3,0,130,24,36,60,60,16,11,62,59,28,93,1,33,

  44,42,42,26,18,42,42,0,50,31,75,97,98,111,111,109,0,7,46,64,

  24,24,119,32,56,17,110,64,2,26,2,2 };

  

// this structure defines all the variables and events of your control interface

struct {

  

    // input variables

  uint8_t button_01; // =1 if button pressed, else =0

  float edit_01;

  

    // other variable

  uint8_t connect_flag;  // =1 if wire connected, else =0

  

} RemoteXY;  

#pragma pack(pop)

  
  

// Servo

Servo myservo;

const int servoPin = 5;

  

// Stepper

const int stepPin = 2;

const int dirPin = 3;

const int stepsPerRevolution = 200;

  

const int maxDegree = 50;

const int minDegree = 0;

const int stepsPerDegree = 200;

int currentAngle = 0;

int setAngle = 0;

  

// Annat

const int LEDpin = 0;

  
  

void setup() {

  //  pinMode (PIN_BUTTON_01, OUTPUT);

  RemoteXY_Init ();

  

  // Servo

  myservo.attach(servoPin);

  myservo.write(0);

  

  pinMode (LEDpin, OUTPUT);

  

  // Stepper

  pinMode(stepPin, OUTPUT);

  pinMode(dirPin, OUTPUT);

  

}

  

void loop() {

// Annat

  RemoteXY_Handler ();

  

  digitalWrite(LEDpin, HIGH);

  

// Servo

  

  if (RemoteXY.button_01 == 1) {

    myservo.write(180);

    RemoteXY_delay(2000) ;

  }

  else {

    myservo.write(0);

  }

  

// Stepper

  if (setAngle != RemoteXY.edit_01){

    setAngle = RemoteXY.edit_01;

  

    if (setAngle < minDegree){

      setAngle = minDegree;

    }

    else if (setAngle > maxDegree){

      setAngle = maxDegree;

    }

    else{

      // Gör inget

    }

  }

  

  if (currentAngle > setAngle) {

    digitalWrite(dirPin, HIGH);

  

    for(int x = 0; x < stepsPerDegree; x++)

    {

      digitalWrite(stepPin, HIGH);

      RemoteXY_delay(1) ;

      digitalWrite(stepPin, LOW);

      RemoteXY_delay(1) ;

    }

    currentAngle--;

  

  }

  else if (currentAngle < setAngle) {

    digitalWrite(dirPin, LOW);

  

    for(int x = 0; x < stepsPerDegree; x++)

    {

      digitalWrite(stepPin, HIGH);

      RemoteXY_delay(1) ;

      digitalWrite(stepPin, LOW);

      RemoteXY_delay(1) ;

    }

    currentAngle++;

  }

  else {

    // Gör ingeting

  }

  

/*

  // Set motor direction clockwise

  digitalWrite(dirPin, HIGH);

  

  // Spin motor slowly

  for(int x = 0; x < stepsPerRevolution; x++)

  {

    digitalWrite(stepPin, HIGH);

    delayMicroseconds(2000);

    digitalWrite(stepPin, LOW);

    delayMicroseconds(2000);

  }

  delay(1000); // Wait a second

  // Set motor direction counterclockwise

  digitalWrite(dirPin, LOW);

  

  // Spin motor quickly

  for(int x = 0; x < stepsPerRevolution; x++)

  {

    digitalWrite(stepPin, HIGH);

    delayMicroseconds(1000);

    digitalWrite(stepPin, LOW);

    delayMicroseconds(1000);

  }

  delay(1000); // Wait a second

*/

  

}
~~~~


**Ver1**
~~~~
/* ================ KOD FÖR KATAPULT DAVID =============== */

#include <Servo.h>

#include <Stepper.h>

  

// you can enable debug logging to Serial at 115200

//#define REMOTEXY__DEBUGLOG    

  

// RemoteXY select connection mode and include library

#define REMOTEXY_MODE__WIFI_POINT

  

#include <ESP8266WiFi.h>

  

// RemoteXY connection settings

#define REMOTEXY_WIFI_SSID "RemoteXY"

#define REMOTEXY_WIFI_PASSWORD "davidddd"

#define REMOTEXY_SERVER_PORT 6377

#define REMOTEXY_ACCESS_PASSWORD "davidddd"

  

#include <RemoteXY.h>

  

// RemoteXY GUI configuration  

#pragma pack(push, 1)  

uint8_t RemoteXY_CONF[] =   // 72 bytes

  { 255,5,0,0,0,65,0,19,0,0,0,68,97,118,105,100,0,247,2,106,

  200,200,84,1,1,3,0,130,24,36,60,60,16,11,62,59,28,93,1,33,

  44,42,42,26,18,42,42,0,50,31,75,97,98,111,111,109,0,7,46,64,

  24,24,119,32,56,17,110,64,2,26,2,2 };

  

// this structure defines all the variables and events of your control interface

struct {

  

    // input variables

  uint8_t button_01; // =1 if button pressed, else =0

  float edit_01;

  

    // other variable

  uint8_t connect_flag;  // =1 if wire connected, else =0

  

} RemoteXY;  

#pragma pack(pop)

  
  

// Servo

Servo myservo;

const int servoPin = 5;

  

// Stepper

const int stepPin = 2;

const int dirPin = 3;

const int stepsPerRevolution = 200;

  

const int maxDegree = 50;

const int minDegree = 0;

const int stepsPerDegree = 200;

int currentAngle = 0;

int setAngle = 0;

  

// Annat

const int LEDpin = 0;

  
  

void setup() {

  //  pinMode (PIN_BUTTON_01, OUTPUT);

  RemoteXY_Init ();

  

  // Servo

  myservo.attach(servoPin);

  myservo.write(0);

  

  pinMode (LEDpin, OUTPUT);

  

  // Stepper

  pinMode(stepPin, OUTPUT);

  pinMode(dirPin, OUTPUT);

  

}

  

void loop() {

// Annat

  RemoteXY_Handler ();

  

  digitalWrite(LEDpin, HIGH);

  

// Servo

  

  if (RemoteXY.button_01 == 1) {

    myservo.write(180);

    RemoteXY_delay(2000) ;

  }

  else {

    myservo.write(0);

  }

  

// Stepper

  if (setAngle != RemoteXY.edit_01){

    setAngle = RemoteXY.edit_01;

  

    if (setAngle < minDegree){

      setAngle = minDegree;

    }

    else if (setAngle > maxDegree){

      setAngle = maxDegree;

    }

    else{

      // Gör inget

    }

  }

  

  if (currentAngle > setAngle) {

    digitalWrite(dirPin, HIGH);

  

    for(int x = 0; x < stepsPerDegree; x++)

    {

      digitalWrite(stepPin, HIGH);

      RemoteXY_delay(1) ;

      digitalWrite(stepPin, LOW);

      RemoteXY_delay(1) ;

    }

    currentAngle--;

  

  }

  else if (currentAngle < setAngle) {

    digitalWrite(dirPin, LOW);

  

    for(int x = 0; x < stepsPerDegree; x++)

    {

      digitalWrite(stepPin, HIGH);

      RemoteXY_delay(1) ;

      digitalWrite(stepPin, LOW);

      RemoteXY_delay(1) ;

    }

    currentAngle++;

  }

  else {

    // Gör ingeting

  }

  

/*

  // Set motor direction clockwise

  digitalWrite(dirPin, HIGH);

  

  // Spin motor slowly

  for(int x = 0; x < stepsPerRevolution; x++)

  {

    digitalWrite(stepPin, HIGH);

    delayMicroseconds(2000);

    digitalWrite(stepPin, LOW);

    delayMicroseconds(2000);

  }

  delay(1000); // Wait a second

  // Set motor direction counterclockwise

  digitalWrite(dirPin, LOW);

  

  // Spin motor quickly

  for(int x = 0; x < stepsPerRevolution; x++)

  {

    digitalWrite(stepPin, HIGH);

    delayMicroseconds(1000);

    digitalWrite(stepPin, LOW);

    delayMicroseconds(1000);

  }

  delay(1000); // Wait a second

*/

  

}

~~~~