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
* Insert DOI for the document under <gmd:CI_Citation> (after)
```
            </gmd:MD_Identifier>
          </gmd:identifier>
          <gmd:identifier>
            <gmd:MD_Identifier>
              <gmd:code>
                <gco:CharacterString>doi:10.5066/F7SB44QS</gco:CharacterString>
              </gmd:code>
            </gmd:MD_Identifier>
```
* Insert suggested citation under <gmd:MD_LegalConstraints> (after </gmd:useLimitation>)
```
          <gmd:otherConstraints>
            <gco:CharacterString>Please cite this as: Defne, Zafer, and Ganju, N.K., 2018, USGS Barnegat Bay Hydrodynamic Model for March-September 2012: U.S. Geological Survey data release, https://doi.org/10.5066/F7SB44QS</gco:CharacterString>
          </gmd:otherConstraints>
```
* Update project name
```
            <gmd:CI_Citation>
              <gmd:title>
                <gco:CharacterString>CMG_Portal</gco:CharacterString>
              </gmd:title>
              <gmd:date gco:nilReason="inapplicable"/>
              <gmd:citedResponsibleParty>
                <gmd:CI_ResponsibleParty>
                  <gmd:organisationName>
                    <gco:CharacterString>U.S. Geological Survey</gco:CharacterString>
                  </gmd:organisationName>
                  <gmd:contactInfo>
                    <gmd:CI_Contact>
                      <gmd:onlineResource>
                        <gmd:CI_OnlineResource>
                          <gmd:linkage>
                            <gmd:URL>https://cmgdata.usgsportals.net/</gmd:URL>
                          </gmd:linkage>
                          <gmd:protocol>
                            <gco:CharacterString>http</gco:CharacterString>
                          </gmd:protocol>
                          <gmd:description>
                            <gco:CharacterString>U.S. Geological Survey Coastal Marine Geology (CMG) Portal provides model and measurement data together with related geospatial data pertaining to USGS CMG Program activites. </gco:CharacterString>
                          </gmd:description>
                        </gmd:CI_OnlineResource>
                      </gmd:onlineResource>
                    </gmd:CI_Contact>
                  </gmd:contactInfo>
                  <gmd:role>
                    <gmd:CI_RoleCode codeList="http://www.ngdc.noaa.gov/metadata/published/xsd/schema/resources/Codelist/gmxCodelists.xml#CI_RoleCode"
                             codeListValue="publisher">publisher</gmd:CI_RoleCode>
                  </gmd:role>
                </gmd:CI_ResponsibleParty>
              </gmd:citedResponsibleParty>
            </gmd:CI_Citation>
```
* Include <gmd:citedResponsibleParty> for any citation
```
              <gmd:citedResponsibleParty>
                <gmd:CI_ResponsibleParty>
                  <gmd:contactInfo>
                    <gmd:CI_Contact>
                      <gmd:onlineResource>
                        <gmd:CI_OnlineResource>
                          <gmd:linkage>
                            <gmd:URL>https://doi.org/10.2112/SI78-004.1</gmd:URL>
                          </gmd:linkage>
                          <gmd:protocol>
                            <gco:CharacterString>http</gco:CharacterString>
                          </gmd:protocol>
                          <gmd:description>
                            <gco:CharacterString>A subsample of this data release, USGS Barnegat Bay Hydrodynamic Model for March-September 2012, was used to develop a coupler between the Regional Ocean Modeling System (ROMS) and the Water Quality Analysis Simulation Program (WASP). The subsample is exclusive to the Toms River subdomain and covers July–August 2012. 
                            
                            Suggested Citation: Defne, Z.; Spitz, F.J.; DePaul, V., and Wool, T.A., 2017. Toward a comprehensive water-quality modeling of Barnegat Bay: Development of ROMS to WASP coupler. In: Buchanan, G.A.; Belton, T.J., and Paudel, B. (eds.), A Comprehensive Assessment of Barnegat Bay-Little Egg Harbor, New Jersey.
                            </gco:CharacterString>
                          </gmd:description>
                        </gmd:CI_OnlineResource>
                      </gmd:onlineResource>
                    </gmd:CI_Contact>
                  </gmd:contactInfo>
                  <gmd:role>
                    <gmd:CI_RoleCode codeList="http://www.ngdc.noaa.gov/metadata/published/xsd/schema/resources/Codelist/gmxCodelists.xml#CI_RoleCode"
                             codeListValue="publisher">publisher</gmd:CI_RoleCode>
                  </gmd:role>
                </gmd:CI_ResponsibleParty>
              </gmd:citedResponsibleParty>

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