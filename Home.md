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
This extension provides a report on Lombok annotations usage inside the application.    
This is usefull to decide to delombok or not, bit it requires a first analysis to compute the report.     


<a name="situation"></a>
# In what situation should you install this extension?    
* When your JEE application uses Project Lombok' annotations, and you want to understand the consequences in results.     
This extension does not insert-update-delete in the KB, it performs a report once installed on a triplet.       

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

Manage the extension (ServMan) or INCLUDE the extension (AIP Console)        

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

This extension is for application using Lombok and not delomboked.   

<a name="Analysis"></a>
## Analysis processing

Normal process 


<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**ApplicationExtension log**     

TBC

<a name="expect"></a>
# What results can you expect?

A report listing the Lombok annotations usage


<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none  

<a name="Limitations"></a>
# Limitations and potential enhancements

- provide Excel report instead of text report  

<a name="RNs"></a>
## Release Notes

## Version 1.0.0 Release Notes
* Initial publication



