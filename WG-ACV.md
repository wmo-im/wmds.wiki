# Ad-hoc Working Group on Atmospheric Composition Vocabulary (WG-ACV)

---
The goal of this group, established by the TT-WIGOSMD, is to improve the WIGOS vocabulary for atmospheric composition and make it interoperable with other vocabularies. Related issues can be found here: [Project on GitHub](https://github.com/wmo-im/wmds/projects/7)

Volunteers (?):
* Gao Chen (@gaochen-larc)
* Richard Eckman
* Franziska Stürzl (@fstuerzl)
* Markus Fiebig (@markusfiebig)
* Lara Ferrighi (@ferrighi)
* Sebastien Villaume (@sebvi)
* Dagmar Kubistin 
* Charles Brock
* Rebecca Hornbrook
*
---
## Notes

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
-	Review issues #111, #112. Postpoone to FT-2021-2
-	Create new issue for additional elements to describe reference conditions. Determine if these should be code lists or ‘free text’. For example for referenceTemperature, a code table could include elements ambient, heated, 20°C, 25°C, 0°C.

[A posteriori considerations]
Side effects: The search filter of OSCAR/Surface does not include the possibility to select observations/stations based on any particular size-cutoff or reference conditions. Thus, if these are removed from the variable name, any search on the (new) variables would return a mix of specific observations. A challenge is how OSCAR/Surface can convey information on these details to the user even in a station report. An observation is defined in the WMDS as a combination of observing facility + observed variable + geometry of observation. This is also how they are implemented in the application. Details like size-cutoff and reference conditions would be defined on the level of deployment, but these details are not presently shown in the sub-headings. A user-friendly solution for this needs to be found in the application (and related CRs be prioritized …).

### **TT-WIGOSMD Meeting, 26.11.2020**
Introduction