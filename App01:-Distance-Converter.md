## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Output an error message for an invalid distance entered
4. Convert that distance into feet
5. Output the equivalent distance in feet
6. Input a distance in feet and convert it to miles     
7. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

8. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
9. Prompt the user to select which unit to convert to (Miles, feet or Metres)
10. Convert the from distance entered into the to distance using the selected units.
11. Output the distance in the to distance units.     

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

12. A Mobile Phone App version of the distance converter or
13. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
![Activity Diagram](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/Images/Activity%20Diagram.png)
### Class Diagram
![Activity Diagram](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/Images/UML_Class%20Diagram.png)

## Required Screen Shots
### Screen Shot 1 to 6
#### Feet To Miles
![Feet To Miles](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/Images/FeetToMiles.png)
#### Miles To Feet
![Miles To Feet](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/Images/MilesToFeet.png)
#### Feet To Miles
![Feet To Metres](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/Images/FeetToMetres.png)
#### Metres To Feet
![Metres To Feet](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/Images/MetresToFeet.png)
#### Metres To Miles
![Metres To Miles](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/Images/MetresToMiles.png)
#### Miles To Meters
![Miles To Meters](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/Images/MilesToMetres.png)
**Terminal Window Text File Tests 1 to 6**

[Terminal Window Text File](https://github.com/BNU-CO452/bluej-apps21-SudathNawagamuwage21/blob/master/app214-stock-intellij/tests/Tests%201%20to%206.txt)   

![Screen Shot](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/SS_MilesToFeet2.jpg)
### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.
### Screen Shot 4
Screen shots showing that the outstanding features are working

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)

*This screen shot needs replacing by the students own unit testing*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 | 10560  | Correct Result |
| 02 | Feet to Miles | feet = 5280 | 1 | 1 | Correct Result |
| 03 | Miles to Metres | metres = 200 | 321868 | 321868 | Correct Result |
| 04 | Metres to Miles | metres = 500 | 0.3106 | 0.3106 | Correct Result |
| 05 | Metres to Feet | metres = 100 | 328.084 | 328.084 | Correct Result |
| 06 | Feet to Metres | feet = 50 | 15.2399 | 15.2399 | Correct Result |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | feet = 1.0m | Error Message & & repeat| INVALID NUMBER! | The input is not accepted |
| 02 | Invalid distance | miles = -1.m | Error Message & & repeat | INVALID NUMBER! | The input is not accepted |
| 03 | Invalid unit choice | choice = 6 | Error Message & & repeat | Number must be between 1 and 3 | The input is not accepted |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. No option to go back and changer the input once is entered.
2. Need user interface improvement for the distance convertor.
3. Converter have only three units to convert. 
4. User should have more conversion option.
5. System only do one conversation at the time.
