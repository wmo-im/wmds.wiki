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
* Dagmar Kubistin 
* Rebecca Hornbrook (@rhornbrook)
* John Nowak (@jbnowak-larc)
* Charles Brock
* Ellsworth Judd Welton (@ejwelton)
---
## Meetings

[Notes from past meetings](https://github.com/wmo-im/wmds/wiki/Meeting-notes)

Next meeting: 17 Mar 2021, 14 UTC

## Objectives
### Overview
The main objective of this group is to improve characteristic aspects of an observation in WIGOS:
- Variables and path structures of atmospheric variables (Code table for observed variables with domain "Atmosphere": 1-01-01)
    - Review existing subdomains
    - Identify missing variables 
    - Provide descriptions
- Sampling attributes and method details
 
Therefore the discussion focuses on the following dimensions of an observation (marked in **bold**): 
* observation = observed variable x geometry x procedure
* **observed variable = domain x subdomain(s) x variable** 
* procedure = **sampling** x processing x reporting
* **sampling = size x pressure x temperature x humidity**
* processing = sample treatment x method x **method details** x instrument x operator
* **method details = wave length(s) x free text**
* operator = an individual involved in making the observation

**Observed variables**
* variable = biogeochemical species or physical quantity
* domains and subdomains (table in progress)

|Domain| Subdomain_1 | Subdomain_2 | Subdomain_3 | Subdomain_4|
|-|-|-|-|-|
|Atmosphere | | | | |
|Atmosphere | Aerosol | | | |
|Atmosphere | Gas| | | |
|Atmosphere | POPs| | | |
|Atmosphere | Radionuclide| | | |
|Atmosphere | Total Atmospheric Deposition| | | |
|Terrestrial| | | | |
|Ocean | | | | |
|Outer Space | | | | |

### Work plan
Issues: 
- Definitions of carbon variables (elemental_carbon, equivalent_black_carbon, equivalent_black_carbon_mass, total_carbon)
[Total carbon variables for codetable 1-01-01.csv](https://github.com/wmo-im/wmds/issues/168)
- [1-01-01: distinction between primary and secondary physical particle properties](https://github.com/wmo-im/wmds/issues/182)
- [1-01-01: Use of term "aerosol" in observed variable table](https://github.com/wmo-im/wmds/issues/181)
- [1-01-01 Add variables for radionuclides](https://github.com/wmo-im/wmds/issues/212)
- [1-01-01 additional variables](https://github.com/wmo-im/wmds/issues/255)
- [6-02 Sample treatment (new codelist)](https://github.com/wmo-im/wmds/issues/112)
- Aerosol speciation 

For ideas regarding sampling attributes (code tables for e. g. size range), please feel free to edit this page: [Overview of observations and sampling procedures](https://github.com/wmo-im/wmds/wiki/Observations,-observed-variables-and-sampling-procedures)

## Notes

[Vocabularies for atmospheric composition](https://github.com/wmo-im/wmds/wiki/Vocabularies-for-atmospheric-composition)

[Information on WMDS and the WIGOS metadata information model](https://github.com/wmo-im/wmds/wiki/The-idea-and-concept-behind-WMDS) (TT-WIGOSMD)

All issues related to this working group can be found here: [Project on GitHub](https://github.com/wmo-im/wmds/projects/7)
