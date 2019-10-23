There is a [script](https://github.com/wmo-im/wmds/blob/master/scripts/test-gen.py) that can be used to generate the TTL files and, if needed, publish them to the code-registry. The actual processing logic is contained in a [module](https://github.com/wmo-im/wmds/tree/master/scripts/registry_deployment) which is located in the scripts/ folder.

The script can be used to only generate the TTL files, or to generate the TTL files and subsequently publish them to the codes-registry. For this to happen, once needs to have access the the codes-registry and generate a temporary token, which needs to be passed to the publish function in the script. In order to know which tables to process, the script uses the file [wmdr-tables.csv](https://github.com/wmo-im/wmds/blob/master/tables_en/wmdr-tables.csv) and then opens the files contained in tables_en to obtain a list of items.

The wmds repository is linked to the travis-ci continuous integration engine and will check for each commit if all code-tables are valid and can be turned into valid TTLs. The configuration of travis is done in the file ".travis.yml" in the repository root.

 