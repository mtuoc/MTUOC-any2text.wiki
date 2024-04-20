## Introduction

This set of scripts and programs can convert files in several formats to text files. It uses the library [textract](https://textract.readthedocs.io/en/stable/). Refer to its documentation for the list of available file formats. MTUOC-any2text is offered in several different versions:

* To transform a single file or all the files in a given directory.
* To use in the terminal or with a Graphical User Interface (GUI).

The combination of these two conditions gives 4 versions of the program:

* MTUOC-any2text.py: converts a single file using the terminal.
* MTUOC-any2textGUI: converts a single file using the Graphical User Interface (GUI).
* MTUOC-any2textDIR.py: converts all files in a directory using the terminal.
* MTUOC-any2textDIRGUI.py: converts all files in a directory using the Graphical User Interface (GUI).

**Prerequisites**

The prerequisites are given in the requirements.txt file. To install them use:

```pip install install -r requirements.txt```

or ```pip3``` depending on your installation.

## MTUOC-any2text.py

This program convert a single file using the terminal. You can use the option -h to get the help of the program:

```
python3 MTUOC-any2text.py -h
usage: MTUOC-any2text.py [-h] -i INPUTFILE [-f]

MTUOC-any2text: A script to convert several file formats to text using textract. See available file
formats and requirements at: https://textract.readthedocs.io/en/stable/

optional arguments:
  -h, --help            show this help message and exit
  -i INPUTFILE, --input INPUTFILE
                        The input file to convert.
  -f, --fixpdf          Fix some issues in PDF conversion.
```

To convert the docx file named file.docx you can write:

```python3 MTUOC-any2text.py -i file.docx```

The converted text file will be named file.docx.txt

When converting PDF files, you can use the -f option to try to fix the incorrect line breaks in the document. It uses a simple heuristic so it is advisable to convert without the -f option and check the results, and if incorrect line breaks appear, then use the -f option and check if the conversion is better.

## MTUOC-any2textGUI 

This program converts a single file using the Graphical User Interface (GUI). When starting the program, the following GUI appears:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-any2textGUI.png)

Use the **Select file** button to select the file to convert, and the **Convert!** button to convert it to text. You can activate the **Fix PDF** option for PDF files that produce incorrect line breaks.

## MTUOC-any2textDIR.py

A program to convert all files in a directory using the terminal. You can use the -h option to get the help of the program.

```
python3 MTUOC-any2textDIR.py -h
usage: MTUOC-any2textDIR.py [-h] -i INPUTDIR -o OUTPUTDIR [-f]

MTUOC-any2textDIR: A script to convert several file formats to text using textract. It convert all
the files in one directory and stores the converted files in another directory (if the output
directory does not exists, it will be created). See available file formats and requirements at:
https://textract.readthedocs.io/en/stable/

optional arguments:
  -h, --help            show this help message and exit
  -i INPUTDIR, --input INPUTDIR
                        The input dir containing the files to convert.
  -o OUTPUTDIR, --output OUTPUTDIR
                        The output dir where the converted files will be stored. If it doesn't
                        exist, it will be created
  -f, --fixpdf          Fix some issues in PDF conversion.
```

To convert all the files in the folder inDIR and save the converted files in the outDIR directory (if the directory doesn't exist, it will be created), do:

```python3 MTUOC-any2textDIR.py -i inDIR -o outDIR```

The names of the converted files will be the same of the original files adding .txt.

When converting PDF files, you can use the -f option to try to fix the incorrect line breaks in the document. It uses a simple heuristic so it is advisable to convert without the -f option and check the results, and if incorrect line breaks appear, then use the -f option and check if the conversion is better.

## MTUOC-any2textDIRGUI.py

A program to convert all files in a directory using the Graphical User Interface (GUI). When starting the program, the following GUI appears:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-any2textDIRGUI.png)

Use the **Select input dir.** button to select the input directory containing the files to convert, the **Select output dir.** button to select the directory where the converted files will be stored, and the **Convert!** button to convert all the files to text. You can activate the **Fix PDF** option for PDF files that produce incorrect line breaks.