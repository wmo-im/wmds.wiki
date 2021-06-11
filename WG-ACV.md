# Ad-hoc Working Group on Atmospheric Composition Vocabulary (WG-ACV)

---
The goal of this group, established by the TT-WIGOSMD, is to improve the WIGOS vocabulary for atmospheric composition and make it interoperable with other vocabularies. 

**Members**
* Jörg Klausen (@joergklausen)
* Gao Chen (@gaochen-larc)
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

9 June 2021, 13:00 - 14:30 UTC (wrap-up for FT2021-2)

#### Agenda:
1. Welcome (5')
1. Approval of minutes (5')
1. Syntax of variable names and tags
1. Review of issues, [project board](https://github.com/wmo-im/wmds/projects/7)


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
## Information model of WIGOS metadata (v2021-06-12)
The information of WIGOS is a profile of ISO/OGC Observations and Measurements (O&M). It models an observation as a combination of various aspects of an observation that may influence the result, combined here using an operator 'x' (the current focus of WG-ACV are the aspects marked in **bold**):

* observation = featureOfInterest x observedProperty x geometry x procedure
* featureOfInterest = domain = {Atmosphere|Terrestrial|Earth|Ocean|Outer Space} - NB: See [#277](https://github.com/wmo-im/wmds/issues/277) for discussion.
* **observedProperty = matrix x variable** 
* **matrix** = the specific physical phase of interest for the observation - NB: See [#278](https://github.com/wmo-im/wmds/issues/278) for discussion.
* **variable** = biogeochemical species or physical quantity
* geometry = {point|line|area|volume|vertical profile|total column} as defined in [Geometry](http://codes.wmo.int/wmdr/Geometry)
* procedure = **sampling** x processing x **reporting**
* **sampling = particleSizeRange x sizing methodology x pressure x temperature x humidity x wavelength/frequency**
* **particleSizeRange** - see [#270](https://github.com/wmo-im/wmds/issues/270) for discussion.
* processing = sample treatment x method x method details x instrument (x operator)
* method = bio/physico/chemical principle used to make the observation
* method details = free text describing specifics of the method of observation
* instrument = manufacturer x model x serial number
* operator = an individual involved in making the observation
* reporting = pressure x temperature x humidity x unit x ... 

---
## Priority issues for WG-ACV
All issues related to this working group can be found at: [Project on GitHub](https://github.com/wmo-im/wmds/projects/7)

---
## Notes and useful links

Code list: [Register: Observed variable - measurand (atmosphere)](https://codes.wmo.int/wmdr/ObservedVariableAtmosphere),
csv-version of the code list: [Table 1-01-01](https://github.com/wmo-im/wmds/blob/master/tables_en/1-01-01.csv),
WIGOS model: [XML schema](https://schemas.wmo.int/wmdr/1.0/html/)

[Vocabularies for atmospheric composition](https://github.com/wmo-im/wmds/wiki/Vocabularies-for-atmospheric-composition)

[Information on WMDS and the WIGOS metadata information model](https://github.com/wmo-im/wmds/wiki/The-idea-and-concept-behind-WMDS) (TT-WIGOSMD)

[WG-ACV project on GitHub](https://github.com/wmo-im/wmds/projects/7)

