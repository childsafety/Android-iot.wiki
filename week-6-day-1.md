LINEAR ACTUATOR

A linear actuator is an actuator that creates motion in a straight line, in contrast to the circular motion of a conventional electric motor. Linear actuators are used in machine tools and industrial machinery, in computer peripherals such as disk drives and printers, in valves and dampers, and in many other places where linear motion is required. Hydraulic or pneumatic cylinders inherently produce linear motion. Many other mechanisms are used to generate linear motion from a rotating motor.

const int button1Pin = 2;   
const int button2Pin = 4;     
const int relay1Pin =  7;      
const int relay2Pin =  8;     

int button1State = 0;       
int button2State = 0;         
const int sensorPin = 0;   
int sensorValue = 0;  
void setup() { 
  
  
  
  Serial.begin(9600);  
  
  
  pinMode(button1Pin, INPUT);     
  pinMode(button2Pin, INPUT);    
 
  pinMode(relay1Pin, OUTPUT);    
  pinMode(relay2Pin, OUTPUT);    
}
void loop(){
  
  
  
  sensorValue = analogRead(sensorPin); 
 
  Serial.println(sensorValue);    
  

  button1State = digitalRead(button1Pin);
  button2State = digitalRead(button2Pin);
  
  
  if (button1State == HIGH && button2State == LOW) {     
   
    digitalWrite(relay1Pin, HIGH);  
  } 
  
  else if (digitalRead(relay1Pin) == HIGH) {
    
    digitalWrite(relay1Pin, LOW); 
  }
  
  
  if (button1State == LOW && button2State == HIGH) {     
    
    digitalWrite(relay2Pin, HIGH);  
  } 
 
  else if (digitalRead(relay2Pin) == HIGH) {
   
    digitalWrite(relay2Pin, LOW); 
  }  
}


Controlling A Linear Actuator With An Arduino

[stextbox id=”grey”]


const int relay1 = 6; //Arduino pin that triggers relay #1
const int relay2 = 7; //Arduino pin that triggers relay #2

void setup() {

pinMode(relay1, OUTPUT);
pinMode(relay2, OUTPUT);

}

void extendActuator() {
digitalWrite(relay1, HIGH);
digitalWrite(relay2, LOW);
}


[stextbox id=”grey”]

void retractActuator() {
digitalWrite(relay1, LOW);
digitalWrite(relay2, HIGH);
}

void stopActuator() {
digitalWrite(relay1, LOW);
digitalWrite(relay2, LOW);

void loop() {
extendActuator();
delay(1000);

stopActuator();
delay(1000);
retractActuator();
delay(1000);

stopActuator();
delay(5000);


const int relay1 = 7; //Arduino pin that triggers relay #1
const int relay2 = 6; //Arduino pin that triggers relay #2

[/stextbox]


