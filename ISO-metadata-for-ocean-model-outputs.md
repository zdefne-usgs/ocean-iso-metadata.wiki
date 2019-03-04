Welcome to the ocean-iso-metadata wiki!
We are currently using the ISO service installed on our Thredds server to convert generate ISO metadata. An example can be found  following the link below, and clicking on the link next to Access: ISO 

http://geoport-dev.whoi.edu/thredds/sand/usgs/Projects/BBLEH/run071tRX/catalog.html?dataset=sand/usgs/Projects/BBLEH/run071tRX/00_dir_roms.ncml

### 1. Create an ncml file with yaml2ncml
As explained in [Add datasets to an existing THREDDS Data Server](https://github.com/USGS-CMG/usgs-cmg-portal/wiki/Procedure-to-contribute-model-output-to-the-portal)
for more details, see the [yaml2ncml page](https://github.com/USGS-CMG/yaml2ncml), and an [example YAML file](https://github.com/USGS-CMG/yaml2ncml/blob/master/tests/roms_0.yaml) used to create a [ROMS NcML file](https://github.com/USGS-CMG/yaml2ncml/blob/master/tests/base_roms_test.ncml). You can use this YAML file as a template to populate your own YAML file.

`yaml2ncml roms.yaml --output=roms.ncml`

### 2. Manual edits

This programmatically created metadata data is then [manually edited](https://github.com/zdefne-usgs/ocean-iso-metadata/wiki/Manual-edits-to-ISO-xml) to complete any missing parts and to enhance the content.

### 3. Resources

See [[Resources]] for some related information and more inspiration.
