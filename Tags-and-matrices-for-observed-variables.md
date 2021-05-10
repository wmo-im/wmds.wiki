# Concept
An observed variable is defined by the following equation: **Observed variable = Domain x Matrix (optional) x Species or state variables** (with a unique id/notation). A chemical species appears multiple times in the list of observed variables, when it can occur in more than one domain or matrix. The existing path structure will be replaced by tags to prevent abiguities in the categorisation but still allow the user to search for certain groups of variables.  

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


# Vocabulary
## Domains

|Domain|Definition|
|---|---|
Atmosphere|
Earth|
Ocean|
Outer Space|
Terrestrial|

Issue [#277 1-06-01 New code list "Domain"](https://github.com/wmo-im/wmds/issues/277) contains a proposal to include this table in the WIGOS Metadata Standard in Category 1: Observed variable.

## Domain tags
Similar to other tags, domain tags are 'classifiers' for variables. They can be assigned to variables for which the concept of 'matrix' is not defined. **Q: Should a tag be assigned if it is part of the variable name?**

|Tag |Definition|Atmosphere |Earth |Ocean |Outer Space |Terrestrial | Status |
|---|---|---|---|---|---|---|---|
|Bioaerosols|aerosols of biological origin|x|||||uncontroversial|
|Clouds|condensed water in the atmosphere|x|||||uncontroversial|
|Humidity||x|||||?needed?|
|Lightning||x|||||uncontroversial|
|Precipitation||x|||||uncontroversial|
|Pressure||x|||||uncontroversial|
|Radiation||x||x|||uncontroversial|
|Radionuclides||x|||||uncontroversial|
|Temperature||x|||||uncontroversial|
|Visibility||x|||||uncontroversial|
|Wind||x||x|||uncontroversial|
|Physical Properties||||x|||uncontroversial|
|Biology|||||x|||?needed?|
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

Tags with sub-tags:
- Bioaerosols: {Pollen: {...}, Fungi}
- Clouds: {Position, Ice, Liquid water, Type, Optical properties}
- Lightning: {Position}
- Radiation: {Solar, IR, UV}
- Visibility: {Obscurations}

## Matrices 
|Matrix |Definition| Atmosphere |Earth |Ocean |Outer Space |Terrestrial |
|---|---|---|---|---|---|---|
|Gas phase||x|x|x|x|x|
|Particle phase||x|x|x|x|x|
|Aerosol|Gas + particle phase|x|||||
|Dry deposition||x|||||
|Wet deposition||x|||||
|Total deposition|Dry + wet deposition|x|||||
|Cloud particle|Ice + liquid cloud droplets|x|||||
|...|||||||

Issue [#278 1-06-02 New code list "Matrix"](https://github.com/wmo-im/wmds/issues/278) contains a proposal to include this table in the WIGOS Metadata Standard in Category 1: Observed variable.

## Matrix tags
|Tag |Definition|Gas phase |Particle phase |Aerosol |Dry deposition |Wet deposition |Total deposition |
|---|---|---|---|---|---|---|---|
|Greenhouse Gas||x||||||
|Reactive Gas||x||||||
|VOC||x||||||
|POP||x|x|x|x|x|x|
|PAH||x|x|x|x|x|x|
|Alkane||x||||||
|Alkene||x||||||
|Alkyne||x||||||
|Inorganic anions|||x|||||
|Inorganic cations|||x|||||
|Major inorganic components|||x|||||
|Organic anions|||x|||||
|Organic cations|||x|||||
|Trace elements|||x|x|x|x|x|
|Carbon species||x|x|||||
|Nitrogen containing compound||x|x|||||
|Phosporus containing compond||x|x|||||
|Sulphur containing compond|||x|||||
|Inrganic acid||||||x|x|
|Organic acid||||||x|x|
|Physical Properties|||x||||
|Optical Properties||||x|||

