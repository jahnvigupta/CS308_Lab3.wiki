# Software requirements specification

## Introduction
    
`File-Inspector` is a Graphical User Interface Driven Tool/Application that can be used to obtain statistical data about the words and the sentences of an ASCII file which will be provided by the user as input.

The project is completely based on the python programming language.

This document describes the details of the requirements this tool is expected to incorporate and fulfill.

1. ### Need and Purpose
    Computers are all about the processing of information. The information has to be organized in a systematic way so that computer can find it when need it. A file is a piece of information which is stored on a computer.

    With introduction of new technologies like IoT and evolving hardware, the information and inturn the number of files are increasing exponentially. Hence, analysing these files in a short unit of time is a neccessity. `File Inspector` tries to capture the essence of analysis a file quickily by means of statistical data and plots.

2. ### Intended Audience
    This document is intended for the software developers and designers. Dr. Padmanabhan Rajan, the client for the software may also read the document.

3. ### Referances
    [1] [Tkinter Official Documentation](https://docs.python.org/3/library/tkinter.html)
    <br>
    [2] [Guide to GUI Programming](https://realpython.com/python-gui-tkinter/)
    <br>
    [3] [File Analyser Tools](https://www.manageengine.com/data-security/file-analysis/file-analysis-tool.html)
    <br>
    [4] [Importance of File Analysis](https://www.researchgate.net/publication/288202570_File_Analysis)

___

## Description

1. ### Features and Functions 

    1. ### Features

        The tool is expected to provide an option for the user to navigate and choose any ASCII file on his system and allow him to obtain statistical data about the words and the sentences of the same. Need to handle only text files, other formats not needed.

        The tool should also provide a button to navigate and select another file containing a list of keywords. It should show all the occurrences of the sentences in the input file containing those keywords.

    2. ### Functions

        The statistical information to be generated includes -

        * Number of words
        * Number of sentences
        * Number of newlines
        * Histogram for word frequency
        * Most frequently occurring words
        * Least frequently occurring words
        * Sentences containing keywords


2. ### Users

    * Students
    * Content Writers
    * Teachers
    * Corporate Staff

3. ### Operating Environment

    1. ### Hardware

        `File Inspector` requires an entry-level PC for small-medium sized files (upto 100 MB).

    1. ### Software

        `File Inspector` can run on any recent version of Linux, such as Ubuntu, Debian, Fedora Core,Redhat Enterprise, etc.

        It should solely uses `Python` language for scripting. It may use several libraries in its aid for development.

___

## Specific Requirements

* The user should be able to refresh dynamically changed file, i.e. the user may update the file, save it on the disc and close the editor. The tool must provide an option to fetch the new statistical data by providing a Refresh Button.

* No need to display the text file in the software.

* Only use `Python` and its libraries for development. No need to use any Web-based framework like `Django` and `Flask` for the GUI. Library like `tkinter` would work.

___