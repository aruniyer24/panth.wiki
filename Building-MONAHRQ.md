# ****Building MONAHRQ****

**Overview**

MONAHRQ consists of two key components that must be compiled before MONAHRQ can generate websites. These are the .NET solution (`MONAHRQ.sln`) and the AngularJS website template (in `MONAHRQ\Resources\Templates\Site.Src`).

To compile MONAHRQ from source:  
    1.	Ensure that all prerequisites listed in *MONAHRQ Application* and *MONAHRQ Website* below are installed  
    2.	Compile all projects in `MONAHRQ.sln`  
    3.	Compile the generated website template in `MONAHRQ\Resources\Templates\Site.Src`  

**MONAHRQ Application**

The MONAHRQ application was developed and compiled using Microsoft Visual Studio on Windows 10 using Debug or Release configuration for “Any CPU” platform.

The only requirement for building and running MONAHRQ is the Microsoft Access Database Engine 2010. The MONAHRQ solution may be compiled using Visual Studio or MSBuild. Other build engines and IDEs are untested.

External dependencies required by the MONAHRQ solution are managed by Nuget. You will need to perform a Nuget restore prior to building the solution or any individual projects.

**MONAHRQ Website**

The MONAHRQ website template is made with AngularJS and is compiled with Node.js grunt. The source code is located in `MONAHRQ\Resources\Templates\Site.Src` and the compiled template is located in `MONAHRQ\Resources\Templates\Site`.

The following software packages are required to build the website:  
* Git  
* Ruby 2.2.4 (x64) or later  
* Sass (C++ or Ruby version)
* Node.js and NPM with the following packages:  
    * Bower
    * grunt (installed locally and globally)
    * grunt-contrib-sass

:warning: The build process assumes that Git, Ruby, Sass and Node.js have been added to your `PATH` environment variable.

External dependencies required by the MONAHRQ website are managed by npm and bower. You will need to restore packages using `npm install` and `bower install` prior to building the website with grunt. To build the website, execute `grunt build` from the `Site.src` directory. 

**MONAHRQ Extensibility**

MONAHRQ was designed with modularity in mind. Many core components are implemented as modules using techniques described in this document, such as `Monahrq.Wing.Ahrq` and `Monahrq.Wing.HospitalCompare`. 

 
![alt text](https://github.com/AHRQ/MONAHRQ-Open-Source/blob/master/Images/BuildingMONAHRQFig1.png)  
Figure 1 MONAHRQ component overview

MONAHRQ offers four options to developers wishing to extend its functionality:


|    Name                    |    Applications                                                                                                                                                                                                        |    Language      |
|----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
|    **XML Wing**                |  · Defining a custom Data Set <br>   · Creating new reports <br> · Defining measures and topics                                                                                                                                   |    XML           |
|    **Report Definition** (See Note 1)    |    · Creating a new report                                                                                                                                                                                             |    XML           |
|    **Flutter**                |    · Writing the web UI for a report                                                                                                                                                                                   |    AngularJS     |
|    **.NET Wing**              |    · Defining a custom Data Set  <br> · Customizing the import or mapping process for a Data Set <br>  · Generating data for a new report <br>  · Defining measures and topics <br>   · Changing other aspects of MONAHRQ’s behavior    |    C#, VB.NET    |

****Wings (XML) and Flutters****

The Open Source XML Wings and Flutters Framework allows developers to define custom data set types (Wings) and associated reports using only XML, and custom UIs for generated reports (Flutters) using AngularJS. 

Wings and Flutters developed using this framework are loaded into MONAHRQ by the Host User through the “Manage Wings & Flutters” tab of the Settings library.

See [https://github.com/AHRQ/MONAHRQ-Framework]() for more information on the open source MONAHRQ framework.

****Report Definitions****

Report definitions are XML files parsed by MONAHRQ at runtime. They may be embedded in an XML Wing or added to the MONAHRQ program directory as a stand-alone report. For more information, see *Report Definition File*.

****.NET Wings****

A .NET Wing is the most feature-rich option for extending MONAHRQ’s functionality. It is implemented as a .NET class library that exports new types using MEF and Prism. The bulk of this document is applicable to .NET Wings. For more information, see *Writing a .NET Wing*.

Note 1 : Report definitions may be included as part of an XML Wing