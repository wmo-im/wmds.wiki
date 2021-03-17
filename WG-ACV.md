# Ad-hoc Working Group on Atmospheric Composition Vocabulary (WG-ACV)

---
The goal of this group, established by the TT-WIGOSMD, is to improve the WIGOS vocabulary for atmospheric composition and make it interoperable with other vocabularies. 

**Useful links**

Code list: [Register: Observed variable - measurand (atmosphere)](https://codes.wmo.int/wmdr/ObservedVariableAtmosphere),
csv-version of the code list: [Table 1-01-01](https://github.com/wmo-im/wmds/blob/master/tables_en/1-01-01.csv),
WIGOS model: [XML schema](https://schemas.wmo.int/wmdr/1.0/html/)

**Volunteers**
* Gao Chen (@gaochen-larc)
* Richard Eckman
* Franziska Stürzl (@fstuerzl)
* Markus Fiebig (@markusfiebig)
* Sebastien Villaume (@sebvi)
* Dagmar Kubistin (@dkubisti) 
* Rebecca Hornbrook (@rhornbrook)
* John Nowak (@jbnowak-larc)
* Charles Brock
* Ellsworth Judd Welton (@ejwelton)
---
## Meetings

### [Notes from past meetings](https://github.com/wmo-im/wmds/wiki/Meeting-notes)

### Next Meeting

17 Mar 2021, 14 UTC

#### Agenda:
1. Progress report on issues
    * @markusfiebig
        * [1-01-01: Use of term "aerosol" in observed variable table](https://github.com/wmo-im/wmds/issues/181)
        * [1-01-01 Path structure of Aerosol (particle phase) composition variables](https://github.com/wmo-im/wmds/issues/257)
        * [1-01-01: distinction between primary and secondary physical particle properties](https://github.com/wmo-im/wmds/issues/182)
        * [Total carbon variables for codetable 1-01-01.csv](https://github.com/wmo-im/wmds/issues/168)
        * [1-01-01 additional variables (mostly originating from EBAS)](https://github.com/wmo-im/wmds/issues/255)
    * @ejwelton
        * [1-01-01 Inclusion of aerosol speciation from remote sensing](https://github.com/wmo-im/wmds/issues/258)
    * @joergklausen
        * [6-02 Sample treatment (new codelist)](https://github.com/wmo-im/wmds/issues/112) 
    * Dagmar, Rebecca, John
        * issues for gas variables needed?

1. Assign responsible persons to specify the requirements for describing the following aspects of an observation: 
    * particle size, sizing methodology 
    * relative humidity
    * temperature
    * pressure
    * wave length/frequency


---
## Objectives of WG-ACV
### Overview
The main objective of this group is to improve the vocabulary on atmospheric composition. This vocabulary is used in the WIGOS metadata representation. The overarching objective of the WIGOS metadata standard, for which the WIGOS metadata representation provides the information model, is to 'document observations to enable adequate use'. Therefore, the WIGOS information model endeavors to capture the characteristic aspects of an observation.

### Specific tasks
- Variables and path structures of atmospheric variables (Code table for observed variables with domain "Atmosphere": 1-01-01)
    - Review existing subdomains
    - Identify missing variables and suggest how they can be organized
    - Provide descriptions that define the variables unambiguously
- Sampling attributes and method details
    - Identify the key attributes of the process of observation that determine the result 
---
## Information model of WIGOS metadata 
The information of WIGOS is a profile of ISO/OGC Observations and Measurements (O&M). It models an observation as a combination of various aspects of an observation that may influence the result, combined here using an operator 'x' (the current focus of WG-ACV are the aspects marked in **bold**):

* observation = observed variable x geometry x procedure
* **observed variable = domain x subdomain(s) x variable** 
* domain = {Atmosphere|Terrestrial|Earth|Ocean|Outer Space}
* **subdomain(s)** = groupings of variables providing more context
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
## Current organization of [variables in the atmospheric domain](http://codes.wmo.int/wmdr/ObservedVariableAtmosphere)
 
|Domain| Subdomain_1 | Subdomain_2 | Subdomain_3 | _Comment_|
|-|-|-|-|-|
|Atmosphere | Aerosol |  |  | _Proposal to change the term "Aerosol" to "Particle phase":_ [#181](https://github.com/wmo-im/wmds/issues/181)|
|Atmosphere | Aerosol | Composition |  | _Branch overstructured?_ [#257](https://github.com/wmo-im/wmds/issues/257) |
|Atmosphere | Aerosol | Composition | Inorganic anions | |
|Atmosphere | Aerosol | Composition | Inorganic carbonaceous | |
|Atmosphere | Aerosol | Composition | Inorganic cations | |
|Atmosphere | Aerosol | Composition | Inorganic nitrogen species | |
|Atmosphere | Aerosol | Composition | Major inorganic components | |
|Atmosphere | Aerosol | Composition | Organic anions | |
|Atmosphere | Aerosol | Composition | Organic carbonaceous | |
|Atmosphere | Aerosol | Composition | Trace elements| |
|Atmosphere | Aerosol | Optical properties | | |
|Atmosphere | Aerosol | Physical properties - primary | | _Distinction between primary and secondary physical particle properties_ [#182](https://github.com/wmo-im/wmds/issues/182) |
|Atmosphere | Aerosol | Physical properties - primary | Volcanic ash | |
|Atmosphere | Aerosol | Physical properties - primary | Dust | |
|Atmosphere | Aerosol | Physical properties - secondary | | |
|Atmosphere | Gas| Greenhouse gas | CFCs | |
|Atmosphere | Gas| Greenhouse gas | Halocarbons | |
|Atmosphere | Gas| Greenhouse gas | Halon | |
|Atmosphere | Gas| Greenhouse gas | HCFCs | |
|Atmosphere | Gas| Greenhouse gas | HFCs| |
|Atmosphere | Gas| Greenhouse gas | PFCs| |
|Atmosphere | Gas| Other gas  | | |
|Atmosphere | Gas| Ozone | | |
|Atmosphere | Gas| Reactive gas| Nitrogen containing compounds | |
|Atmosphere | Gas| Reactive gas| Sulfur containing compounds | |
|Atmosphere | Gas| Reactive gas| VOC | |
|Atmosphere | POPs| PAH | | |
|Atmosphere | POPs| POP | | |
|Atmosphere | Radionuclide| | | |
|Atmosphere | Total Atmospheric Deposition| Inorganic acid | | |
|Atmosphere | Total Atmospheric Deposition| Inorganic anions | | |
|Atmosphere | Total Atmospheric Deposition| Inorganic cations | | |
|Atmosphere | Total Atmospheric Deposition| Inorganic nitrogen species | | |
|Atmosphere | Total Atmospheric Deposition| Organic acid | | |
|Atmosphere | Total Atmospheric Deposition| Trace elements | | |

---
## Priorities of EG-ACV
The following issues were identified as priorities: 
- Definitions of carbon variables (elemental_carbon, equivalent_black_carbon, equivalent_black_carbon_mass, total_carbon)
[Total carbon variables for codetable 1-01-01.csv](https://github.com/wmo-im/wmds/issues/168)
- [1-01-01: distinction between primary and secondary physical particle properties](https://github.com/wmo-im/wmds/issues/182)
- [1-01-01: Use of term "aerosol" in observed variable table](https://github.com/wmo-im/wmds/issues/181)
- [6-02 Sample treatment (new codelist)](https://github.com/wmo-im/wmds/issues/112)
- [1-01-01 Inclusion of aerosol speciation from remote sensing](https://github.com/wmo-im/wmds/issues/258) 
- [1-01-01 Path structure of Aerosol (particle phase) composition variables](https://github.com/wmo-im/wmds/issues/257)
- [1-01-01 Add variables for radionuclides](https://github.com/wmo-im/wmds/issues/212)
- [1-01-01 additional variables](https://github.com/wmo-im/wmds/issues/255)

For ideas regarding sampling attributes (code tables for e. g. size range), please feel free to edit this page: [Overview of observations and sampling procedures](https://github.com/wmo-im/wmds/wiki/Observations,-observed-variables-and-sampling-procedures)

All issues related to this working group can be found here: [Project on GitHub](https://github.com/wmo-im/wmds/projects/7)

---
## Notes and useful links

[Vocabularies for atmospheric composition](https://github.com/wmo-im/wmds/wiki/Vocabularies-for-atmospheric-composition)

[Information on WMDS and the WIGOS metadata information model](https://github.com/wmo-im/wmds/wiki/The-idea-and-concept-behind-WMDS) (TT-WIGOSMD)

[WG-ACV project on GitHub](https://github.com/wmo-im/wmds/projects/7)

