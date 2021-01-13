# Ad-hoc Working Group on Atmospheric Composition Vocabulary (WG-ACV)

---
The goal of this group, established by the TT-WIGOSMD, is to improve the WIGOS vocabulary for atmospheric composition and make it interoperable with other vocabularies. Related issues can be found here: [Project on GitHub](https://github.com/wmo-im/wmds/projects/7)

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
* John Nowak
---
## Notes

### **Meeting, 13.01.2021**

Participants:
Sebastien Villaume, Dagmar Kubistin, Gao Chen, John Nowak, Rebecca Hornbrook, Markus Fiebig, Jörg Klausen, Franziska Stürzl

**Agenda:**

Welcome

Introduction of the participants (10’)

Short explanation of the WIGOS model (jkl 5’)

Goals of this group (stf 5’)
-	Improve vocabulary for atmospheric composition variables (including a review of the path structure, [overview, state 11/2020](https://wmoomm.sharepoint.com/:b:/s/wmocpdb/EVLdDDZFRRxClRk0UunaPEcBGCEZUPE_KKhv7tPhTHUQ3Q?e=bYS7P3))

-	Acceptance in other communities
-	Ensure interoperability with other vocabularies

Deficiencies in the WIGOS vocabulary for atmospheric variables (stf 5’)
-	Combination observed variable + attributes in the variable name
-	Variables without descriptions/definitions

WIGOS vocabulary in relation to other vocabularies (stf 5’)
-	CF Convention Standard Names, Common Code Table C-14 etc.

Discussion and next steps (30’)
-	Standard conditions (RH, T, P,…?) as code lists or by numbers?
-	Assign experts to the relevant issues
-	Next meeting (17.02.21?)



---
### **Meeting, 07.01.2021**

Participants: Gao Chen, Jörg Klausen, Franziska Stürzl

**Observed variable in WIGOS Metadata Standard**

Definition: “Variable indended to be measured, observed or derived, including the biogeophysical context” [[Guide to the WMO Integrated Global
Observing System](https://library.wmo.int/doc_num.php?explnum_id=10040)]

Currently the codelist for for observed vaiables (atmosphere) (table 1-01-01) is a mixture of constituents and constituents + certain conditions. Possible combinations of variables and observing conditions leads to a long list of observed variables.

Example: 
The variable “\Atmosphere\Aerosol\Composition\Inorganic anions\Chloride (Cl-), PM1” consists of the name of the constituents itself: Chloride (Cl-) and the size cut-off PM1 as an attribute.

Constituent/physical quantity + Size range + reference conditions (humidity, temperature, pressure)

The code list for observed variables should be reduced to contain only the constituents. Size range and reference conditions are stored separately. The proposed approach in the issues ([#111](https://github.com/wmo-im/wmds/issues/111), [#112](https://github.com/wmo-im/wmds/issues/112)) needs to be reviewed. 
Idea: Create a new code table for size ranges, information on humidity, temperature and pressure should be expressed numerically without a code table. 

**Approach for aerosol variables in the Atmospheric Composition Variable Standard Name Recommendations**

Source: [https://www-air.larc.nasa.gov/missions/etc/AtmosphericCompositionVariableStandardNames.pdf](https://www-air.larc.nasa.gov/missions/etc/AtmosphericCompositionVariableStandardNames.pdf)

Standard Name = MeasurementCategory_CoreName_MeasurementMode_DescriptiveAttributes

The “CoreName” represents the constituent, while information on the size range and other conditions are provided as “DescriptiveAttributes”. Depending on the “MeasurementCategory” there are five tables for “DescriptiveAttributes”: Relative humidity, sizing technique, size range, wave length and reporting attributes.

* Size ranges (Table 4.3.3)

SizeRange | Description 
-- | -- 
Nucl | Nucleation-mode aerosols: 0.001-0.1 μm diameter
Accu | Accumulation-mode aerosols: 0.1-1 μm diameter
Coarse | Coarse-mode aerosols: greater than 1 μm diameter
Bulk | No distinction in size of particle being measured
PM1 | Submicron aerosols: less than 1 μm diameter
PMx | Particles with diameter under X μm diameter
XtoY | Size Range from X to Y, e.g., NucltoAccu

Nucl + Accu = PM1

A similar code table needs to be implemented in WIGOS (concrete proposal required!), including the following entries.

PMx: PM2.5, PM10

XtoY: PM10toPM1, PM10toPM2.5

* Relative humidity (Table 4.3.1)

MeasurementRH| Description 
-- | -- 
RHd | Reduced relative humidity in the sampling system, typically less than 40 %
RHa | Relative humidity at ambient conditions
RHsp | Sampling system relative humidity at specified level
None| Not applicable to variable

This is similar to the distiction between “ambient” and “heated” in the proposed table for the sampling procedure ([#111](https://github.com/wmo-im/wmds/issues/111)). It is preferred to be able to give a numeric value specifying the relative humidity.

* Sizing technique (Table 4.3.2)

It needs to be determined whether these attributes are necessary in WIGOS.

Actions:
* create proposal for a size range table
* determine other critical issues: variables for mixtures, treatment of other modifiers (not in the context  of aerosols)
---
### **Meeting, 16.12.2020**

Participants: Markus Fiebig, Jörg Klausen, Franziska Stürzl

 
Results 
 
**Semantic inconsistency in aerosol vocabulary**
 
Definition: 
Aerosol: gas phase + particle phase (liquid or solid)

Therefore the distinction between \Atmosphere\Gas and \Atmosphere\Aerosol is semantically incorrect. It was proposed to replace the term "Aerosol" by "Particle phase" (see issue #181).
 

Modifiers currently in use in table 1-01-01 are ambiguous:
"total aerosol", meaning “without size cut-off” -> replace by "TSP" ("total suspended particles"
"total aerosol", meaning “gas and particle phase” -> replace by "gas + particle phase" (similar to "in air and aerosol")
To do: identify how variables are used in OSCAR (establish list of stations, with last update and by whom)
 
**Systematic approach for modifiers** 

Modifiers connect variable names with information about reference conditions and size fractions.
 
Issue: The use of modifiers in table 1-01-01 is not ideal as it leads to an unnecessarily long list of variables, if all possible combinations are included. 

Proposal: Separate modifiers from variable names (see issue #173). Review elements proposed for new table "Sampling procedure" (Issue #111) that currently combines size cut off + sampling condition. Review elements proposed for new table "Sample treatment" (Issue #112). Establish new elements for reference conditions (referencePressure, referenceTemperature, referenceHumidity) for use in DataTypes ‘Sampling’ and ‘Reporting’. This involves an extension of the WMDR model (!).

![WMDR Schema, Process and Deployment](http://schemas.wmo.int/wmdr/1.0/html/EARoot/EA1/EA1/EA12.png)

Action:
-	Review issues #111, #112. Postpone to FT-2021-2
-	Create new issue for additional elements to describe reference conditions. Determine if these should be code lists or ‘free text’. For example for referenceTemperature, a code table could include elements ambient, heated, 20°C, 25°C, 0°C.

[A posteriori considerations]
Side effects: The search filter of OSCAR/Surface does not include the possibility to select observations/stations based on any particular size-cutoff or reference conditions. Thus, if these are removed from the variable name, any search on the (new) variables would return a mix of specific observations. A challenge is how OSCAR/Surface can convey information on these details to the user even in a station report. An observation is defined in the WMDS as a combination of observing facility + observed variable + geometry of observation. This is also how they are implemented in the application. Details like size-cutoff and reference conditions would be defined on the level of deployment, but these details are not presently shown in the sub-headings. A user-friendly solution for this needs to be found in the application (and related CRs be prioritized …).

---
### **TT-WIGOSMD Meeting, 26.11.2020**
Introduction: [presentation slides](https://wmoomm.sharepoint.com/:b:/s/wmocpdb/EU8cfjvXJxtIv8BmpUrc6zkBI2wPME33eAmubw8WWfkizA?e=8aCMvg)