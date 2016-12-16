## Prerequisites
* python 2.7 with
  - csv
  - argparse
  - xml  
  - lxml

* saxon 9
* pdflatex
* pdftk 

## Set up 
In the _vars.mk_ file you need to edit
>LATEX = pdflatex command  
SAXON = saxon 9 command  
SAXONOPTS = extension of saxon if need be  

You can modify the value of these variables if you are not using the standard template and class register file:  
>TEMPLATE_TEX = mark2texfiles.xslt  
REGFILE = Class_Register.xml  

 
