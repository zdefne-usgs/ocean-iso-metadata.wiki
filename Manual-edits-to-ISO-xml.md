* Replace text (ncml text: ISO text):

```
issued: publication
```

* The following needs attention
```
Organization info and Contact Info missing for people other than Originator
Example links for units do not work
sediment_bed_thickness is not a CF standard name
multiple entries of long, lat, coordinate_s_g1 etc. in automatically created ISO
```

* Include keywords. e.g.

```
  <attribute name="keywords" value="Earth Science Services > Models > Ocean General Circulation Models (OGCM)/Regional Ocean Models, Earth Science Services > Models > Weather Research/Forecast Models, Earth Science > Oceans > Ocean Temperature > Potential Temperature, Earth Science > Oceans > Salinity/Density > Salinity, Earth Science > Oceans > Sea Surface Topography > Sea Surface Height, Earth Science > Oceans > Ocean Circulation > Ocean Currents"/>
  <attribute name="processing_level" type="String" value="The model results were compared against available water level, velocity, salinity and temperature measurements in the bay."/>
  <attribute name="locations" value="Continent > North America > United States Of America > New Jersey, Ocean > Atlantic Ocean > Nrth Atlantic Ocean"/>
  <attribute name="locations_vocabulary" value="GCMD Location Keywords"/>
  <attribute name="keywords_vocabulary" value="GCMD Science Keywords" />
  <attribute name="standard_name_vocabulary" value="CF Standard Name Table v39"/>
  <attribute name="Metadata_Conventions" type="String" value="Unidata Dataset Discovery v1.0"/>
  <attribute name="Metadata_Link" type="String" value="https://www.sciencebase.gov/catalog/item/59f8af92e4b063d5d309f043"/>
  <attribute name="time_coverage_start" type="String" value="2012-03-01T00:00:00"/>
  <attribute name="time_coverage_end" type="String" value="2012-10-01T00:00:00"/>
  <attribute name="time_coverage_durationn" type="String" value="P0Y7M" />
  <attribute name="time_coverage_resolution" type="String" value="PT30M" />
  <attribute name="geospatial_vertical_min" type="String" value="0"/>
  <attribute name="geospatial_vertical_max" type="String" value="25.0"/>
  <attribute name="geospatial_vertical_positive" value="down" />  
  <attribute name="geospatial_vertical_units" value="meter" />
  <attribute name="geospatial_vertical_resolution" value="0.01" />  
  <attribute name="date_created" value="2015-04-01" />
  <attribute name="date_modified" value="2015-04-01" />
  <attribute name="date_issued" value="2017-12-01" />
  <attribute name="date_metadata_modified" value="2017-11-01" />
  <attribute name="institution" value="U.S. Geological Survey" />
  <attribute name="acknowledgment" value="Funding was provided by the Coastal and Marine Geology Program of the U.S. Geological Survey the New Jersey Department of Environmental Protection. Assistance was provided by John Warner for numrical modeling, Jennifer Miselis and Brian Andrews for model grid. Hydrologic data were collected by the New Jersey Water Science Center of the U.S. Geological Survey " />
  <attribute name="comment" value="Selected model output fields are also available at the USGS Oceanographic Data and Model Portal, http://cmgdata.usgsportals.net" />
```