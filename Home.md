Welcome to the com.castsoftware.uc.lombok.inventory wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a report on **Lombok annotations usage** inside the application.    
This is usefull to decide to delombok or not, but it requires a first analysis to compute the report.     


<a name="situation"></a>
# In what situation should you install this extension?    
* When your JEE application uses Project Lombok' annotations, and you want to understand the consequences in results.     
This extension does not insert-update-delete in the KB, it generates a report at the end of analysis (end application extension point).       

How can one notice such a configuration is required ?     
* When the Java application's survey lists `Project Lombok` in libraries used.    
* When the Maven project file lists `lombok`as dependency.    
  

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** and above.     

<a name="SupportedDBMS"></a>
# Supported DBMS servers

All supported by AIP.   


<a name="Configuration"></a>
# Configuration instructions

no configuration required   

<a name="Operation"></a>
# Operation instructions

**Manage** the extension (ServMan) or **INCLUDE** the extension (AIP Console)        

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

This extension is for applications using Lombok and not delomboked.   

<a name="Analysis"></a>
## Analysis processing

Normal process 


<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results...and get the report (V1.0.x):       
* Check the logs described below:     
**ApplicationExtension log**     

The presence of below statictics is a sign the execution performed well.     

Running plugin com.castsoftware.uc.lombok.inventory...     
LOMBOK-001 - Enter end_application     
######################      Lombok Inventory Report     ######################    
 count    decorated object type    annotation full name               ratio decorated/total    
    13    Java Class               lombok.Data                        10.000%      
    12    Java Class               lombok.AllArgsConstructor          9.231%      
     9    Java Class               lombok.NoArgsConstructor           6.923%      
     5    Java Class               lombok.extern.slf4j.Slf4j          3.846%      
     5    Java Class               lombok.Builder                     3.846%      
     3    Java Class               lombok.Getter                      2.308%      
     3    Java Class               lombok.Setter                      2.308%       
     1    Java Field               lombok.Getter                      0.177%      
     1    Java Field               lombok.Setter                      0.177%      
     1    Java Class               lombok.EqualsAndHashCode           0.769%      
######################   End of Lombok Inventory Report  ######################    
LOMBOK-002 - End end_application    
Done running plugin com.castsoftware.uc.lombok.inventory.      

Sample Excel report   

From Console   

Console screen-shot TOBE   

XLS screen-shot TOBE    

<a name="expect"></a>
# What results can you expect?

A report (inside log + Excel report) listing the Lombok annotations usage.    
This report can be used to understand the usage of Lombok annotations :      
 - which annotations ?
 - to which extent ? when only a small part of the application source code is affected, it is not worth the delombok.     


<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none  

<a name="Limitations"></a>
# Limitations and potential enhancements

- generate and publish Excel report, instead of current text report (inside the log) --> FIXED in v1.2.0   
- provide insights on QRs affected by the annotations (list the potential false+, or at least the number of violations, on a series of QRs) 

<a name="RNs"></a>
## Release Notes

## Version 1.0.0 Release Notes
* Initial publication

## Version 1.1.0 Release Notes
* Enhanced report, with ratio of objects decorated versus total  
and formatting to ease the reading of the report  

## Version 1.1.1 Release Notes
* Cleaning and testing.    
* Message in case of Zero annotation.    

## Version 1.2.0 Release Notes
* Upgrade SDK API to cast_upgrade_1_6_5   
* Report : added Excel Report, published to be visible in CMS / Console execution reports         

## Version 1.2.1 Release Notes
* Fix minor issue in column width. If set_column() is applied to a single column the value of first_col and last_col should be the same      

## Version 1.2.2 Release Notes
* Fixed Report name (as it appear in CMS Report table) , from Excel filename to 'Lombok Inventory'    
* Cleaned extension package thanks to NuGet exclusion of __pycache__ folders, carrying unwanted files (cached from local tests)    

## Version 1.2.3 Release Notes
* Tentative fix : 1.2.2 appear not working on some environments : no processing visible in log...     
* Removed __pycache__ folders cleaning.
* result : issue in 1.2.2 FIXED : Excel report is generated (when at least 1 Lombok annotation is found and resolved).  

## Version 1.2.4 Release Notes
* Upgrade of API level to 1.6.13 (from 1.6.5 previously)   
