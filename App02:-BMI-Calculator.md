## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children

## UML Design
### Activity Diagram Main Menu
![Activity Diagram](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/ConsoleAppProject/Diagrams/App02/Main_Actvity.png)
### Activity Diagram
![Activity Diagram](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/ConsoleAppProject/Diagrams/App02/Activity_Diagram.png)
### Class Diagram
![Class Diagrm](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/ConsoleAppProject/Diagrams/App02/App02_classes_Diagrams.png)

## Required Screen Shots
### Screen Shot 1 to 6
#### Main Menu
![Main Menu](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/Images/App02/Main_Menu.png)
#### Imperial Under Weight
![Under Weight](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/Images/App02/Imperial_Under_Weight.png)
#### Imperial Normal Range
![Normal Range](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/Images/App02/Imperial_Normal_Range.png)
#### Imperial Over Weight
![Over Weight](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/Images/App02/Imperial_Over_Weight.png)
#### Matric Obese Level 1
![Obese Level 1](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/Images/App02/Matric_Obese_1.png)
#### Matric Obese Level 11
![Obese Level 11](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/Images/App02/Matric_Obese_11.png)
#### Matric Obese Level 111
![Obese Level 111](https://github.com/SudathNawagamuwage21/ConsoleApps15/blob/master/Images/App02/Matric_Obese_111.png)

## Feature Testing
### Unit Testing (50% of Testing)
![Unit Testing]()

### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    

![BMI Calculator](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Console-BMI.jpg)    

### Web Screen Shots 
*Please replace or remove these web example screen shots*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |

*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Now menu have “Quit” option to exit the system.
2. User interface still need an improvement.
3. Web interface provided the graphical user interface.
4. The system provides the user to have many options to calculate the BMI.
5. Need to have a more user details (Name, age, gender).