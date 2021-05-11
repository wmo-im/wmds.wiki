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
|POP|persistent organic pollutant|x|x|x|x|x|x|uncontroversial|
|PAH|polyaromatic hydrocarbon|x|x|x|x|x|x|uncontroversial|
|Alkane||x||||||uncontroversial|
|Alkene||x||||||uncontroversial|
|Alkyne||x||||||uncontroversial|
|Inorganic species|Chemical compound that typically lacks C-H bonds|x|x|x|x|x|x|uncontroversial|
|Organic species|Chemical compound that typically contains C-H bonds |x|x|x|x|x|x|uncontroversial|
|Major inorganic components|||x|x|x|x|x|?needed|
|Anion|Negatively charged chemical species||x|x|x|x|x|uncontroversial|
|Cation|Positively charged chemical species||x|x|x|x|x|uncontroversial|
|Trace element|||x|x|x|x|x|uncontroversial|
|N species|Chemical compound containing nitrogen|x|x|x|x|x|x|uncontroversial|
|P species|Chemical compound containing phosphorous|x|x|x|x|x|x|uncontroversial|
|S species|Chemical compound containing sulphur|x|x|x|x|x|x|uncontroversial|
|Acid|Chemical compound that can donate a proton or accept an electron pair|x|x|x|x|x|x|uncontroversial|
|CFC|Chlorinated fluorinated compound|x||||||uncontroversial|
|HCFC|Hydro chlorinated fluorinated compound|x||||||uncontroversial|
|HFC|Hydro fluorinated compound|x||||||uncontroversial|
|PFC|Perfluorinated compound|x||||||uncontroversial|
|Halocarbon|Halogenated compound|x||||||uncontroversial|
|Halon|Organohalogen compounds containing bromine and fluorine and one or two carbons|x||||||uncontroversial|
|Aromatic|Organic compound with cyclic, planar structure with pi-bonds in resonance|x|x|x|x|x|x|uncontroversial|
|Aldehyde|Organic compound that has a -CHO functional group|x|x|x|x|x|x|uncontroversial|
|Ketone|Organic compound that has a -C-(C=O)-C- functional group|x|x|x|x|x|x|uncontroversial|
|Ether|Organic compound that has a -C-O-C- functional group|x|x|x|x|x|x|uncontroversial|
|Ester|Organic compound that has a -C(O)-O-C- functional group|x|x|x|x|x|x|uncontroversial|
|Alcohol|Organic compound that has a -C-OH functional group|x|x|x|x|x|x|uncontroversial|
|Terpene|Organic compounds with the formula (C5H8)n|x|x|x|x|x|x|uncontroversial|
|OVOC|Oxygenated volatile organic compound|x||||||uncontroversial|
|BVOC|Biological volatile organic compound|x||||||uncontroversial|
|Nitrile/cyano|Organic compound that has a -C≡N functional group|x|x|x|x|x|x|uncontroversial|
|C species|Chemical compound containing carbon|x|x|x|x|x|x|useful/needed?|
|H species|Chemical compound containing hydrogen|x|x|x|x|x|x|useful/needed?|
|O species|Chemical compound containing oxygen|x|x|x|x|x|x|useful/needed?|
|Physical property||x|x||x|||useful/needed?|
|Optical property||x|x|||x||useful/needed?|
|Composition||x|x|x|x|x|x|useful/needed?|
|Carbonaceous material||x|x|x|x|x|x|useful/needed?|
