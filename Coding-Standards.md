#Language - "C#"
##Conventions to follow while coding
###Basic
* Separate all the different objects and methods with a single empty line  
```c#
public void method1 ()  
{  
}  

public void method2 ()  
{  
}  
```
* Indent your code properly for all sections within your curly brackets {}  
```c#
public void method ()  
{  
    code goes here;  
}  
```
_Make sure all your curly brackets {} are all on the same line!_  

* When creating private methods, always follow this naming convention:  
_oneTwoThree  

* When creating public classes, always follow the Pascal naming convention:  
OneTwoThree  
_When creating names that have abbreviations, PascalCase should be followed:_  
    * HtmlHelper  
    * FtpTransfer  
    * UIControl  
_ie. if the abbreviation is less than 3 letters, it should be all capitals_  

* When creating method names, always follow camelCase naming convention:  
oneTwoThree

* **DO NOT** use underscores to differentiate identifiers in names:
    * timeLeft = **_good!_**
    * time_Left = **_bad!_**

###Advanced
* Ensure that all your methods are created as simplistically as possible!  
    * Eg. use **concatenation** to merge multiple method outputs:

This is **_bad!_**  
```c#
Console.WriteLine("hahahahahahahaha");
```
This is **_good!_**
```c#
var syllable = "ha";
var laugh = "";
for (var i = 0; i < 10; i++)
{
    laugh += syllable;
    Console.WriteLine(laugh);
}
```