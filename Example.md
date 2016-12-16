## Prepare:
### create list of students

The first step is to create a comma separated values file which contains the list of students in the class together with the student ID and email. The default name for the file is _students\_list.csv_ and the format is "Name, Surname, ID, email":

> $ less examples/students_list.csv     
Eega    , Beeva, 00001, ebeeva01@umouseton.mou   
Clarabelle, Cow, 00002, ccow01@umouseton.mou   
Minnie, Mouse, 00003, mmouse01@umouseton.mou   
Mickey, Mouse, 00004, mmouse02@umouseton.mou   
Phantom, Blot, 00005, pblot01@umouseton.mou    

### create assignment information

Then you need to create a comma separated values file which contains information on the module. The default name for the file is _module\_details.csv_ and the format is "Institution, Module ID, Module name, teacher name, teacher email, assignment type/name":

> $ less examples/students_list.csv   
Department of Maths --- University of Mouseton, MATH001, Freshmice Maths, Professor Ludwig Von Drake, LvDrake@umouseton.mou, Test on derivatives 

### create marker scheme
Finally you need to provide the marking scheme according to which you are going to mark the assignment. The default name for the file is _marking\_scheme.csv_ and the format is "Task description, available marks for the task":

> $ less examples/module_description.csv     
derivative correctly defined, 2  
basic derivatives, 1  
chain rule correctly applied, 1  
product rule correctly applied, 1  

## Mark:

### create the class register
The class register is created by
`python2.7 PATH_TO_MLH/makeclassregister.py`