Welcome to the ocean-iso-metadata wiki!
We are currently using the ISO service installed on our Thredds server to convert generate ISO metadata. An example ISO metadata can be found  following the link [here](http://geoport-dev.whoi.edu/thredds/sand/usgs/Projects/BBLEH/run071tRX/catalog.html?dataset=sand/usgs/Projects/BBLEH/run071tRX/00_dir_roms.ncml), and clicking on the link next to [Access: ISO](http://geoport-dev.whoi.edu/thredds/iso/sand/usgs/Projects/BBLEH/run071tRX/00_dir_roms.ncml?catalog=http%3A%2F%2Fgeoport-dev.whoi.edu%2Fthredds%2Fsand%2Fusgs%2FProjects%2FBBLEH%2Frun071tRX%2Fcatalog.html&dataset=sand%2Fusgs%2FProjects%2FBBLEH%2Frun071tRX%2F00_dir_roms.ncml).



### 1. Create an ncml file with yaml2ncml
As explained in [Add datasets to an existing THREDDS Data Server](https://github.com/USGS-CMG/usgs-cmg-portal/wiki/Procedure-to-contribute-model-output-to-the-portal)
for more details, see the [yaml2ncml page](https://github.com/USGS-CMG/yaml2ncml), and an [example YAML file](https://github.com/USGS-CMG/yaml2ncml/blob/master/tests/roms_0.yaml) used to create a [ROMS NcML file](https://github.com/USGS-CMG/yaml2ncml/blob/master/tests/base_roms_test.ncml). You can use this YAML file as a template to populate your own YAML file.

`yaml2ncml roms.yaml --output=roms.ncml`

### 2. ncml to ISO metadata
Use the ncISO utility to create ISO metadata from ncml file. For more details see [NOAA PMEL nciso project page](https://github.com/NOAA-PMEL/uafnciso). These instructions and the command below are for ncISO-2.3.4.jar. You can download that or the latest version [here](https://github.com/NOAA-PMEL/uafnciso/releases).

`java -Xms1024m -Xmx1024m -jar ncISO-2.3.4.jar -ts http://geoport-dev.whoi.edu/thredds/sand/usgs/Projects/BBLEH/run071tRX/catalog.xml -num 1 -depth 20 -iso true`

### 3. Manual edits to ISO metadata

This programmatically created metadata data is then [manually edited](https://github.com/zdefne-usgs/ocean-iso-metadata/wiki/Manual-edits-to-ISO-xml) to complete any missing parts and to enhance the content.

### Resources

See [[Resources]] for some related information.
