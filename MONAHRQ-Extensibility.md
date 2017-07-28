# **MONAHRQ Extensibility**

MONAHRQ was designed with modularity in mind. Many core components are implemented as modules using techniques described in this document, such as `Monahrq.Wing.Ahrq` and `Monahrq.Wing.HospitalCompare`. 

 
![alt text](https://github.com/AHRQ/MONAHRQ-Open-Source/blob/master/Images/BuildingMONAHRQFig1.png)  
>Figure 1 MONAHRQ component overview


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

See <https://github.com/AHRQ/MONAHRQ-Framework> for more information on the open source MONAHRQ framework.

****Report Definitions****

Report definitions are XML files parsed by MONAHRQ at runtime. They may be embedded in an XML Wing or added to the MONAHRQ program directory as a stand-alone report. For more information, see [*Report Definition File*](reports#report-definition-file-in-reports).

****.NET Wings****

A .NET Wing is the most feature-rich option for extending MONAHRQ’s functionality. It is implemented as a .NET class library that exports new types using MEF and Prism. The bulk of this document is applicable to .NET Wings. For more information, see [*Writing a .NET Wing*](writing-a-.net-wing#writing-a-.net-wing-in-writing-a-.net-wing).

**_Note 1_** : Report definitions may be included as part of an XML Wing