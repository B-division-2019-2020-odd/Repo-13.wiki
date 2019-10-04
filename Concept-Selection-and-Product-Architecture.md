# Weightage for the Objectives
|Objectives|Weightage|
|--|--|
|Automatic|7|
|Portability|5|
|User Friendly|8|
|Vend Areca Nuts and Pepper|9|
|Fast Processing|6|

# Selected Design

![Selected Design](![WhatsApp Image 2019-10-04 at 14 16 17](https://user-images.githubusercontent.com/54411582/66196697-9d5c0280-e6b6-11e9-8856-d69368b8fccd.jpeg))
# Pugh Chart
|Objectives|Design Idea 1|Design Idea 2|Design Idea 3|
|--|--|--|--|
|Automatic|0|Datum|+|
|Portability|-|Datum|0|
|User Friendly|+|Datum|++|
|Vend Areca Nuts and pepper|+|Datum|+|
|Fast Processing|-|Datum|+|
|+Score|17|0|38|
|-Score|-11|0|0|
|Total|6|0|38|
# Justification
|Design Idea No.1|Objective|Score|Justification|
|--|--|--|--|
|1|Automatic|0|It has the same functionality when compared to the datum|
||Portability|-5|It is very big|
||User Friendly|8|conveyor belt is used and is very easy|
||Vend Areca Nuts and pepper|9|It has the ability to vend proper quantity of arecanut and pepper|
||Fast Processing|-6|It takes long processing which requires lot of time|
|2|Automatic|Datum|Quantity is measured|
||portability|Datum|Machine is small|
||User friendly|Datum|Sweaping is used|
||Vend Areca Nuts and pepper|Datum|It has the ability to vend arecanut nut and pepper|
||Fast processing |Datum|It is a slow process|
|3|Automatic|7|Quantity is measured|
||portability|5|It is lightly small|
|| User friendly|8|
||Vend Areca nuts and pepper|9|It has the ability to vend proper quantity of arecanut and pepper|
||Fast processing|6|It takes little amount of time for dispensing the product|

# List of Subsystems

1.Input

-Accepting the Product Code Provided By the User.

-Validating the Product Code.

2. Dispensing the Item

-Function of the DC Motor.

-Product is being vended.

3.Display

-The Tokens required for the Selected Product.

-Display the Item Being Vended and Indicate through Beeping.
# System Interaction

## Input 

|Interaction|Storage|Display|
|--|--|--|
|Energy Interaction|Yes|Yes|
|Data Interaction|Yes|Yes|
|Material Interaction|Yes|No|

## JUSTIFICATION

As the User Selects the Product Code the system validates it and displays the tokens required for that Product.
The User provides the required tokens which the Machine validates. 

## Storage 

|Interaction|Input|Display|
|--|--|--|
|Energy Interaction|Yes|No|
|Data Interaction|Yes|No|
|Material Interaction|Yes|Yes|

## Justification

After the validation of tokens the Machine starts the process of dispensing the item which involves the rotation of the DC Motor and the product is being dispensed.

## Display

|Interaction|Input|Storage|
|--|--|--|
|Energy Interaction|Yes|Yes|
|Data Interaction|Yes|No|
|Material Interaction|Yes|Yes|

## Justification

After the Product is Dispensed the Machine displays the product dispensed and the user is being notified by a beep sound