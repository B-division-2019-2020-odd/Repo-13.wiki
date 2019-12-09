## Subsystem Name:

Display

## Fabrication Plan:

16*2 LCD

Breadboard 

## Interaction Aspect Details:

When the machine Starts functioning it first starts with the greeting display to the User and then the various information like products available, Selected product etc. 

## Program

#include <LiquidCrystal.h>

const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;

LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

void setup()
 {

  // set up the LCD's number of columns and rows:

  lcd.begin(16, 2);

  // Print a message to the LCD.

  lcd.print("hello, world!");

  Serial.begin(9600);

}

void loop() 
{

  int S1=digitalRead(36);

  lcd.print("Welcome");
  
  delay(1000);

  lcd.clear();

  delay(500);

  lcd.print("Eat Healthy" );

  delay(1000);

  lcd.clear();

  delay(500);

  lcd.print("Be Healthy");

  delay(1000);

  lcd.clear();

  delay(500);

  lcd.print("Enter 1.PEPPER");

  delay(2000);

  lcd.clear();

  delay(500);

  lcd.print("2.ARECA NUTS");

  delay(2000);

  lcd.clear();

  delay(500);

  while(S1==1)

  {

  lcd.print("Insert Token");

  delay(5000);

  lcd.clear();

  delay(500);

  }

  while(S1==0)

 {

 lcd.print("Token Validated");

 delay(3000);

 lcd.clear();

 delay(500);

 }

}
## Image

![](https://raw.githubusercontent.com/B-division-2019-2020-odd/Repo-13/master/Display.jpeg)

# Sprint 1 Testing Phase

## Functionality Test Report:

|Functions|Planned Inputs|Test Procedure|Expected Output|Pass/Fail|
|--|--|--|--|--|
|16*2 LCD|Main Switch On|Using Liquid Crystal header file,and Using lcd.print() and lcd.clear() in program|Displaying the Text Required|Pass|
