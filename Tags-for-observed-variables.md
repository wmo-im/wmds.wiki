# Concept
An observed variable is defined by the following equation: **Observed variable = Domain x Matrix (optional) x Species or state variables** (with a unique id/notation). A chemical species appears multiple times in the list of observed variables, when it can occur in more than one domain or matrix. The existing path structure will be replaced by tags to prevent ambiguities in the categorisation but still allow the user to search for certain groups of variables.  

There are five domains provided by the WIGOS vocabulary. They have different tables in the codes registry, but the entries have unique ids over all tables.
A "matrix" in this context is the medium to which the observation or measurment refer to. Same species in different matrices go into the code list as different observed variables with individual ids. To avoid confusion, the label (= name) or description of an observed variable should contain information on the matrix.
Tags are categories that group variables on domain or matrix level. _To maintain the hierarchical structure the tags can be nested._

### Syntax

||notation|name|description|tags|
|---|---|---|---|---|
|General|[id]|[variable name (quantity)]|[definition] |[tag1, tag2,...]|
|Chemical composition|[id]|[molecular formula (names)] in [matrix] |IUPAC: [...], PubChem CID: [...], CAS Number: [...]|[tag1, tag2,...]|


### Examples
**Variable: Direct solar radiation**
- current path structure
    |notation|path|
    |---|---|
    572|\Atmosphere\Radiation\Solar\Direct solar radiation
- new approach with tags:
    domain: atmosphere, no matrix, tag: Radiation: {Solar}
    |notation|name|description|tags|
    |---|---|---|---|
    |572|Direct solar radiation| |Radiation, Solar|


**Variable: Cl-**
- variables, which are currently in the code list:

    |notation|path|
    |---|---|
    614|\Atmosphere\Aerosol\Composition\Inorganic anions\Chloride (Cl-), PM1
    615|\Atmosphere\Aerosol\Composition\Inorganic anions\Chloride (Cl-), PM10
    616|\Atmosphere\Aerosol\Composition\Inorganic anions\Chloride (Cl-), PM2.5
    617|\Atmosphere\Aerosol\Composition\Inorganic anions\Chloride (Cl-), total aerosol
    539|\Atmosphere\Total Atmospheric Deposition\Inorganic anions\Chloride (Cl-)
- new approach
    1. domain: atmosphere, matrix: Particle phase, tags: Inorganic anions
    1. domain: atmosphere, matrix: Total deposition, tags: Inorganic anions

    |notation|name|description|tags|
    |---|---|---|---|
    |new id|Cl- (chloride) in particle phase|IUPAC: chloride, PubChem CID: 312, CAS Number: 16887-00-6|Inorganic anions|
    |539|Cl- (chloride) in total deposition|IUPAC: chloride, PubChem CID: 312, CAS Number: 16887-00-6| Inorganic anions|

**Variable: CH4**
- variables, which is currently in the code list:

    |notation|path|
    |---|---|
    192| \Atmosphere\Gas\Greenhouse Gas\CH4

- new approach
    1.  domain: atmosphere, matrix: Gas phase, tags: Greenhouse gas, Reactive gas, VOC, Alkane

    |notation|name|description|tags|
    |---|---|---|---|
    |192|CH4 (methane) in gas phase|IUPAC: methane, PubChem CID: 297, CAS Number: 74-82-8| Greenhouse gas, Reactive gas, VOC, Alkane}|


# Tags
## Tags on the Domain level
To group variables for which the concept of 'matrix' is not defined, tags can be defined on the domain level as 'classifiers'. Issue [#277 1-06-01 New code list "Domain"](https://github.com/wmo-im/wmds/issues/277) contains a proposal to add the domains used in the WIGOS Metadata Standard in Category 1: Observed variable as a separate code table.

**Q: Should a tag be assigned if it is part of the variable name?**

The following table lists the tags on the domain level, together with the domains for which these tags are relevant.

|Tag |Definition|Atmosphere |Earth |Ocean |Outer Space |Terrestrial | Status |
|---|---|---|---|---|---|---|---|
|Bioaerosols|particles of biological origin|x|||||uncontroversial|
|Clouds|condensed water in the atmosphere|x|||||uncontroversial|
|Humidity||x|||||?needed?|
|Lightning||x|||||uncontroversial|
|Precipitation||x|||||uncontroversial|
|Pressure||x|||||uncontroversial|
|Radiation||x||x|||uncontroversial|
|Radionuclide||x|||||domain or matrix level?|
|Temperature||x|||||uncontroversial|
|Visibility||x|||||uncontroversial|
|Wind||x||x|||uncontroversial|
|Physical property||||x|||domain or matrix level?|
|Biogeochemical property||||x|||uncontroversial|
|Biological property||||x|||domain or matrix level?|
|Cryosphere||||x||x|uncontroversial|
|Currents||||x|||uncontroversial|
|Topography||||x|||uncontroversial|
|Transmissivity||||x|||?needed?|
|Waves||||x|||uncontroversial|
|Ground water||||||x|uncontroversial|
|Lake||||||x|uncontroversial|
|River||||||x|uncontroversial|
|Land surface||||||x|uncontroversial|
|Soil||||||x|uncontroversial|
|Ice sheet||||x||x|uncontroversial|

Tags with sub-tags:
- Bioaerosols: {Pollen: {...}, Fungi}
- Clouds: {Position, Ice, Liquid water, Type, Optical properties}
- Lightning: {Position}
- Radiation: {Solar, IR, UV}
- Visibility: {Obscurations}

## Tags on the matrix level 
These tags are intended for use for variables where the concept of matrix is defined. See Issue [#278 1-06-02 New code list "Matrix"](https://github.com/wmo-im/wmds/issues/278).

|Tag |Definition|Gas phase |Particle phase |Aerosol |Dry deposition |Wet deposition |Total deposition | Status |
|---|---|---|---|---|---|---|---|---|
|Greenhouse Gas||x||||||uncontroversial|
|Reactive Gas||x||||||?useful?|
|VOC||x||||||uncontroversial|
|POP||x|x|x|x|x|x|uncontroversial|
|PAH||x|x|x|x|x|x|uncontroversial|
|Alkane||x||||||uncontroversial|
|Alkene||x||||||uncontroversial|
|Alkyne||x||||||uncontroversial|
|Inorganic|||x||||x|uncontroversial|
|Organic|||x||||x|uncontroversial|
|Major inorganic components|||x|||||?needed|
|Anion|||x|||||uncontroversial|
|Cation|||x|||||uncontroversial|
|Trace element|||x|x|x|x|x|uncontroversial|
|Carbon species||x|x|||||uncontroversial|
|N species|Molecules containing nitrogen|x|x|||||uncontroversial|
|P species|Molecules containing phosphorous|x|x|||||uncontroversial|
|S species|Molecules containing sulphur||x|||||uncontroversial|
|O species|Molecules containing oxygen||x|||||useful/needed?|
|H species|Molecules containing hydrogen||x|||||useful/needed?|
|Acid||||||x|x|uncontroversial|
|Physical property|||x|||useful/needed?|
|Optical property||||x||useful/needed?|
|Composition||||x||||useful/needed?|
|Carbonaceous||||x||useful/needed?|
|POP|persistent organic pollutant|||||||uncontroversial|
|PAH|polyaromatic hydrocarbon|||||||uncontroversial|
|CFC|chlorinated fluorinated compound|||||||uncontroversial|
|HCFC|hydro chlorinated fluorinated compound|||||||uncontroversial|
|HFC|hydro fluorinated compound|||||||uncontroversial|
|PFC|perfluorinated compound|||||||uncontroversial|
|Halocarbon|halogenated compound|||||||uncontroversial|
|Halon|organohalogen compounds containing bromine and fluorine and one or two carbons|||||||uncontroversial|
|Aromatic|organic compound with cyclic, planar structure with pi-bonds in resonance|||||||uncontroversial|
|Aldehyde|organic compound that has a -CHO functional group|||||||uncontroversial|
|Ketone|organic compound that has a -C-(C=O)-C- functional group|||||||uncontroversial|
|Ether|organic compound that has a -C-O-C- functional group|||||||uncontroversial|
|Ester|organic compound that has a -C(O)-O-C- functional group|||||||uncontroversial|
|Alcohol|organic compound that has a -C-OH functional group|||||||uncontroversial|
|Terpene|organic compounds with the formula (C5H8)n|||||||uncontroversial|
|OVOC|oxygenated volatile organic compound|||||||uncontroversial|
|BVOC|biological volatile organic compound|||||||uncontroversial|
|Nitrile/cyano|organic compound that has a -C≡N functional group|||||||uncontroversial|
