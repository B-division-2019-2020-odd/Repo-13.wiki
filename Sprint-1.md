# subsystem name:dispensing mechanism

## Fabrication plan

Foam sheet for block formation

L clamps for holding the block

Nylon rod for Dispensing Mechanism

10 rpm DC motor. 

## Interaction aspect details
 
when DC motor rotates,wheel attached to it  rotates in anticlockwise direction,and piston attached to the wheel move forward,and materials from the container fall down,and get dispensed

## Program 

void setup() {

 pinMode(44,OUTPUT);

 pinMode(42,OUTPUT);

 pinMode(50,OUTPUT);

 pinMode(48,OUTPUT);

 // put your setup code here, to run once:



 Serial.begin(9600); 

}



void loop() {    

  digitalWrite(42,HIGH);// put your main code here, to run repeatedly:

  digitalWrite(44,HIGH);

  delay(1000);

  digitalWrite(44,LOW);// put your main code here, to run repeatedly:

  digitalWrite(42,HIGH);

  delay(700);

  digitalWrite(44,HIGH);// put your main code here, to run repeatedly:

  digitalWrite(42,LOW);

  delay(700);

  digitalWrite(44,HIGH);// put your main code here, to run repeatedly:

  digitalWrite(42,HIGH);

  delay(1000);

  delay(400);

  digitalWrite(50,HIGH);

  digitalWrite(48,LOW);

  delay(700);

  digitalWrite(50,LOW);

  digitalWrite(48,HIGH);

  delay(700);

  digitalWrite(50,HIGH);

  digitalWrite(48,HIGH);

  delay(600);

}

## image


![](https://github.com/B-division-2019-2020-odd/Repo-13/blob/master/piston%20mechanism.jpeg?raw=true)

## Functionality plan

|Functions|planed inputs|Test procedure|