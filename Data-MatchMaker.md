Data MatchMaker is a framework for matching Research Objects, Repositories and People during the data curation and publication process. This project is licensed under Apache License, Version 2.0 (http://www.apache.org/licenses/LICENSE­2.0). The code is copyrighted and copyright owned by The Trustees of Indiana University. Data MatchMaker is a product of the [Data to Insight Center](http://d2i.indiana.edu/) at Indiana University.

## Quick Start Video

<a href="https://www.youtube.com/watch?v=1wASgJ-3eEA" target="_blank" title="Data MatchMaker Quick Start Video"><img src="https://github.com/Data-to-Insight-Center/Data-MatchMaker/blob/master/docs/images/Data-MatchMaker-Video.png" alt="Data MatchMaker Quick Start Video" width="750" height="360" border="5" /></a>

## Overview

Researchers publish their data to make them shareable, citable and reusable. In most scenarios, after conducting an experiment and curating a collection of data, it is published into a data repository for long term preservation. In data publishing domain, a collection of data is often referred to as a "research object". During the publication process, a persistent identifier (Ex: DOI) is assigned to the research object so that researchers can easily cite it and reuse it. There are many data repositories like [ICPSR](https://www.icpsr.umich.edu/icpsrweb/), [IDEALS](https://www.ideals.illinois.edu/) and [IU SEAD Cloud](http://seadva.d2i.indiana.edu:8081/landing-page/home.html). And also, projects like [SEAD](http://sead-data.net/) and [DataONE](https://www.dataone.org/) help in data publication and reuse.

Research objects can come from various scientific domains. Based on the area of research, there can be many differences in research objects. There are lot of metadata standards used to describe data in the research object based on the scientific domain. In addition to that data formats, way they are interpreted and shared can also be different. On the other hand, the data preservation repositories also differ a lot when it comes to how they persist data, maintain metadata, sharing policies, licences etc. The researcher is also interested in finding the correct place for her data depending on her affiliation, area of research etc. Therefore, in the process of publishing data, it is extremely important to find the right match between the research object, researcher and data preservation repository.

Data MatchMaker helps to find the best matching repository for a new research object created by a certain researcher. It uses information from pre-defined profiles of all three parties as shown in the diagram below.

![](https://github.com/Data-to-Insight-Center/Data-MatchMaker/blob/master/docs/images/standalone-matchmaker.png)

## How Data MatchMaker Works

Data MatchMaker is a rule based framework which provides recommendations for matching research objects, repositories and researchers. Matching rules can be defined using a rules language and those can be dynamically updated in run-time to change the behavior of the Data MatchMaker. Research object, repository and person profiles are represented in JSON-LD format. Data MatchMaker is capable of generating POJO classes for profile templates and using them during rule execution time.

### JSON-LD profiles

Profiles of Research Objects, Repositories and People are represented using JSON-LD documents. Following samples are taken from the matchmaking [sample0](https://github.com/Data-to-Insight-Center/Data-MatchMaker/tree/master/samples/sample0). 

Research Object
```json
    {
      "@context": {
        ...
      },
      "identifier": "sample0-ro1",
      "title": "Sample0 - Research Object",
      "creator": "John Smith",
      "abstract": "Sample research object to test data matchmaker funcitonality",
      "creationDate": "09/20/2016",
      "totalSize": "80000",
      "maxFileSize": "10000",
      "maxCollectionDepth": "3"
    }
```

Repository
```json
    {
      "@context": {
        ...
      },
      "orgidentifier": "repoAlice",
      "repositoryName": "Alice Repository",
      "repositoryURL": "http://mm.sample0.org/repository/alice",
      "maxFileSize": "50000",
      "totalSize": "100000",
      "maxCollectionDepth": "1"
    }
```

Person
```json
    {
      "@context": {
        ...
      },
      "identifier": "http://orcid.org/0000-0003-2934-0002",
      "firstName": "John",
      "lastName": "Smith",
      "email": "jsmith@indiana.edu",
      "affiliation": "Indiana University"
    }
```

As shown in the above samples, all the properties of research objects, repositories and people are represented in JSON-LD profiles. Users of this project can define their own profiles for all three types and configure Data MatchMaker to use their custom profiles.

### Rules

Rules are used to compare properties from profiles during the matchmaking process. For example, most repositories enforce limitations on the size of the research object before accepting it. One can define a rule to check the research object size given in its profile with the size limit set in the repository profile during the matchmaking process to filter out non-matching repositories. Matchmaking rules can be defined to check any condition like accepted metadata types, maximum collection depth etc. Data MatchMaker currently uses [JBoss Drools](http://www.drools.org/) rule engine to execute rules. Users can define rules in a ".drl" file. For example, check the [drools file in sample0](https://github.com/Data-to-Insight-Center/Data-MatchMaker/blob/master/samples/sample0/rules/ruleset1.drl).

### Run-time

During the installation process, Data MatchMaker generates POJO classes for JSON-LD profile templates for research objects, repositories and people. When a new research object comes in for Matchmaking during run-time, all JSON-LD profiles are loaded into memory using the generated POJO classes. Data MatchMaker supports two ways to access profiles. It can load profiles either from local file system or from a remote REST API. After loading the profiles as POJO objects, Drools rules are executed by comparing the property values read from POJO objects.

## Installation

For complete instructions on how to install Data MatchMaker, please see the [installation guide](https://github.com/Data-to-Insight-Center/Data-MatchMaker). 

## Samples

Data MatchMaker comes with a set of samples which can be executed through the command prompt. These samples can be used to understand how Data MatchMaker generates POJO classes using template profiles, how the real profiles are loaded at run-time and how the matching results are presented. Please try the [samples](https://github.com/Data-to-Insight-Center/Data-MatchMaker/tree/master/samples) by following the instructions in the README file.

## Acknowledgement

Data MatchMaker is supported by the [SEAD project](http://sead-data.net/) and the IU [Data to Insight Center](http://d2i.indiana.edu) under the National Science Foundation with cooperative agreement #OCI0940824.

