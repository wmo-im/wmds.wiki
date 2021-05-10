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
Atmosphere|Space extending from the Earth surface towards but excluding Outer Space|
Earth|Space extending from the solid Earth surface inwards|
Ocean|Space of the Earth surface covered with water but excluding water bodies surrounded by land masses|
Outer Space|Space above the Atmosphere around Earth|
Terrestrial|Space normally not covered by the Ocean, comprised of land masses, lakes, rivers, glaciers and ice sheets|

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
|Radionuclide||x|||||uncontroversial|
|Temperature||x|||||uncontroversial|
|Visibility||x|||||uncontroversial|
|Wind||x||x|||uncontroversial|
|Physical property||||x|||uncontroversial|
|Biogeochemical property||||x|||uncontroversial|
|Biology||||x|||Rename to Biological properties?|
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
|Matrix |Definition| Atmosphere |Earth |Ocean |Outer Space |Terrestrial | Status |
|---|---|---|---|---|---|---|---|
|Gas phase|Also called vapour. Molecules are sufficiently far apart to overcome attractive forces and to fill all available space almost uniformly.|x|x|x|x|x|uncontroversial|
|Particle phase|Also called solid. Molecules are arranged in regular pattern, firmly held in place and only able to vibrate within a limited space.  |x|x|x|x|x|defintion needs revision|
|Cloud particle|Ice + liquid cloud droplets|x|||||uncontroversial|
|Liquid phase|Molecules flow easily around each other but are held together by attractive forces. Liquids assume the shape of their containers.|x|x|x|x|x|uncontroversial|
|Aerosol|Gas + particle phase of a multi-phase system where the gas phase dominates the volume. |x|||||uncontroversial|
|Dry deposition|The free fall to Earth directly from the atmosphere of atmospheric trace gases and particulate matter. source: WMO/GAW|x|||||uncontroversial|
|Wet deposition|The process whereby atmospheric gases mix with suspended water in the atmosphere and are then washed out through rain, snow or fog. source: WMO/GAW|x|||||uncontroversial|
|Total deposition|Dry + wet deposition|x|||||uncontroversial|
|...||||||||

Issue [#278 1-06-02 New code list "Matrix"](https://github.com/wmo-im/wmds/issues/278) contains a proposal to include this table in the WIGOS Metadata Standard in Category 1: Observed variable.

## Matrix tags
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
|Nitrogen containing compound||x|x|||||simplify, e.g., 'N species'?|
|Phosporus containing compond||x|x|||||simplify, e.g., 'P species'?|
|Sulphur containing compond|||x|||||simplify, e.g., 'S species'?|
|Oxygen containing compond|||x|||||simplify, e.g., 'O species'?|
|Hydrogen containing compond|||x|||||simplify, e.g., 'H species'?|
|Acid||||||x|x|uncontroversial|
|Physical Properties|||x||||
|Optical Properties||||x|||
|Composition||||x||||Could be viewed as domain tag|
|Carbonaceous||||x|||
|POP|persistent organic pollutant||||||||
|PAH|polyaromatic hydrocarbon||||||||
|CFC|chlorinated fluorinated compound||||||||
|HCFC|hydro chlorinated fluorinated compound||||||||
|HFC|hydro fluorinated compound||||||||
|PFC|perfluorinated compound||||||||
|Halocarbon|halogenated compound||||||||
|Halon|organohalogen compounds containing bromine and fluorine and one or two carbons||||||||
|Aromatic|organic compound with cyclic, planar structure with pi-bonds in resonance||||||||
|Aldehyde|organic compound that has a -CHO functional group||||||||
|Ketone|organic compound that has a -C-(C=O)-C- functional group||||||||
|Ether|organic compound that has a -C-O-C- functional group||||||||
|Ester|organic compound that has a -C(O)-O-C- functional group||||||||
|Alcohol|organic compound that has a -C-OH functional group||||||||
|Terpene|organic compounds with the formula (C5H8)n||||||||
|OVOC|oxygenated volatile organic compound||||||||
|BVOC|biological volatile organic compound||||||||
|Nitrile/cyano|organic compound that has a -C≡N functional group||||||||
