Marker's Little Helper (MLH) consists of a python script (python 2.7) and XML templates (one available so far) that facilitate the marking and feedback of assignments.

The marker needs to provide files with the list of students, the information of the assignment and the marking scheme in a comma separated value format.

By running the python script makeclassregister.py, an XML file is generated (Class_Register.xml) which contains the (empty) class register.

The marker has then to edit the class register file. For each student in the input list the marker assigns points according the input marking scheme and can comment using LaTeX syntax.

When the editing of the class register is completed the latter can be converted in *.tex file by using the available XML template. A further XML template will be provided soon to build a spreadsheet collecting the students result for the assignment. 

An example is given in the example directory.