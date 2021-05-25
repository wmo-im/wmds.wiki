# Ad-hoc Working Group on Atmospheric Composition Vocabulary (WG-ACV)

---
The goal of this group, established by the TT-WIGOSMD, is to improve the WIGOS vocabulary for atmospheric composition and make it interoperable with other vocabularies. 

**Members**
* Jörg Klausen (@joergklausen)
* Gao Chen (@gaochen-larc)
* Richard Eckman
* Franziska Stürzl (@fstuerzl)
* Markus Fiebig (@markusfiebig)
* Sebastien Villaume (@sebvi)
* Dagmar Kubistin (@dkubisti) 
* Rebecca Hornbrook (@rhornbrook)
* John Nowak (@jbnowak-larc)
* Charles Brock (@charlesabrock) 
* Ellsworth Judd Welton (@ejwelton)
---
## Meetings

### [Notes from past meetings](https://github.com/wmo-im/wmds/wiki/Meeting-notes)

### Current Meeting

26 May 2021, 14:00 - 15:00 UTC (wrap-up for FT2021-2)

#### Agenda:
1. Welcome (5')
1. Approval of minutes (5')
1. Syntax of variable names
1. Progress on issues
    1. Ready for FT-2021-2?
        - [#275 1-01-01 Addition of gas phase variables](https://github.com/wmo-im/wmds/issues/275)

             final confirmation of branch needed
  
        - [#112 6-02 Sample treatment (new codelist)](https://github.com/wmo-im/wmds/issues/112)

             final confirmation of branch needed

    1. Status?
         - [#280 1-01-01 Remove particle size range from variable name](https://github.com/wmo-im/wmds/issues/280) (JK)

             issue postponed until WMDR model is adapted

         - [#270 6-01-01 Creation of a new code table ParticleSizeRange](https://github.com/wmo-im/wmds/issues/270) (FS)

             inclusion of size ranges "110 μm equivalent" etc.?

         - [#263 Aerosol variables and WMDR class modifications required to align with OSCAR requirements](https://github.com/wmo-im/wmds/issues/263)
         - [#289 1-01-01 Addition of new particle phase variables and variable descriptions](https://github.com/wmo-im/wmds/issues/289)
         - [#168 Total carbon variables for codetable 1-01-01.csv](https://github.com/wmo-im/wmds/issues/168)

Next meeting: 9 June 2021, 13:00 - 14:30 UTC

### Later
- Presentation on GCMD

---
## Objectives of WG-ACV
### Overview
The main objective of this group is to improve the vocabulary on atmospheric composition. This vocabulary is used in the WIGOS metadata representation. The overarching objective of the WIGOS metadata standard, for which the WIGOS metadata representation provides the information model, is to 'document observations to enable adequate use'. Therefore, the WIGOS information model endeavors to capture the characteristic aspects of an observation.

### Scope and specific tasks
- Variables, path structures of atmospheric variables (Code table for observed variables with domain "Atmosphere": 1-01-01)
    - Review existing subdomains
    - Identify missing variables and suggest how they can be organized
    - Provide descriptions that define the variables unambiguously
- Sampling attributes and method details
    - Identify the key attributes of the process of observation that determine the result 
---
## Information model of WIGOS metadata 
The information of WIGOS is a profile of ISO/OGC Observations and Measurements (O&M). It models an observation as a combination of various aspects of an observation that may influence the result, combined here using an operator 'x' (the current focus of WG-ACV are the aspects marked in **bold**):

* observation = observed variable x geometry x procedure
* **observed variable = domain x matrix x variable** 
* domain = {Atmosphere|Terrestrial|Earth|Ocean|Outer Space}
* **matrix** = the specific physical phase of interest for the observation
* **variable** = biogeochemical species or physical quantity
* geometry = {point|line|area|volume|vertical profile|total column} as defined in [Geometry](http://codes.wmo.int/wmdr/Geometry)
* procedure = **sampling** x processing x **reporting**
* **sampling = size cut-off x sizing methodology x pressure x temperature x humidity x wavelength/frequency**
* processing = sample treatment x method x method details x instrument (x operator)
* method = bio/physico/chemical principle used to make the observation
* method details = free text describing specifics of the method of observation
* instrument = manufacturer x model x serial number
* operator = an individual involved in making the observation
* reporting = pressure x temperature x humidity x unit x ... 

---
## Priority issues for WG-ACV
All issues related to this working group can be at: [Project on GitHub](https://github.com/wmo-im/wmds/projects/7)

---
## Notes and useful links

Code list: [Register: Observed variable - measurand (atmosphere)](https://codes.wmo.int/wmdr/ObservedVariableAtmosphere),
csv-version of the code list: [Table 1-01-01](https://github.com/wmo-im/wmds/blob/master/tables_en/1-01-01.csv),
WIGOS model: [XML schema](https://schemas.wmo.int/wmdr/1.0/html/)

[Vocabularies for atmospheric composition](https://github.com/wmo-im/wmds/wiki/Vocabularies-for-atmospheric-composition)

[Information on WMDS and the WIGOS metadata information model](https://github.com/wmo-im/wmds/wiki/The-idea-and-concept-behind-WMDS) (TT-WIGOSMD)

[WG-ACV project on GitHub](https://github.com/wmo-im/wmds/projects/7)

