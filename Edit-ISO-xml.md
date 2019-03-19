* The following needs attention
  * Organization info and Contact Info missing for people other than Originator
  * Some variables do not have CF standard name. e.g. sediment_bed_thickness
  * multiple entries of long, lat, coordinate_s_g1 etc. in automatically created ISO

* Placeholders for links to units need to be replaced using [this link](https://raw.githubusercontent.com/Unidata/UDUNITS-2/master/lib/udunits2-base.xml) for all units. e.g. 

`<gmd:units xlink:href="https://raw.githubusercontent.com/Unidata/UDUNITS-2/master/lib/udunits2-base.xml#meter"/>`


* Replace text ncml text ``` issued``` with ISO text ```publication```


* Grid spatial represrntation needs to be updated for georeferenced model output (model output with real world coordinates). For example, replace <gmd:MD_GridSpatialRepresentation> under `<gmd:spatialRepresentationInfo>` with `<gmd:MD_Georeferenceable>`
```
    <gmd:MD_Georeferenceable>
      <gmd:numberOfDimensions>
        <gco:Integer>2</gco:Integer>
      </gmd:numberOfDimensions>
      <gmd:axisDimensionProperties>
        <gmd:MD_Dimension>
          <gmd:dimensionName>
            <gmd:MD_DimensionNameTypeCode codeList="http://www.ngdc.noaa.gov/metadata/published/xsd/schema/resources/Codelist/gmxCodelists.xml#MD_DimensionNameTypeCode" codeListValue="vertical">vertical</gmd:MD_DimensionNameTypeCode>
          </gmd:dimensionName>
          <gmd:dimensionSize>
            <gco:Integer>7</gco:Integer>
          </gmd:dimensionSize>
          <gmd:resolution>
            <gco:Measure uom="meter">0.01</gco:Measure>
          </gmd:resolution>
        </gmd:MD_Dimension>
      </gmd:axisDimensionProperties>
      <gmd:axisDimensionProperties>
        <gmd:MD_Dimension>
          <gmd:dimensionName>
            <gmd:MD_DimensionNameTypeCode codeList="http://www.ngdc.noaa.gov/metadata/published/xsd/schema/resources/Codelist/gmxCodelists.xml#MD_DimensionNameTypeCode" codeListValue="temporal">temporal</gmd:MD_DimensionNameTypeCode>
          </gmd:dimensionName>
          <gmd:dimensionSize>
            <gco:Integer>10272</gco:Integer>
          </gmd:dimensionSize>
          <gmd:resolution>
            <gco:Measure uom="minutes">30</gco:Measure>
          </gmd:resolution>
        </gmd:MD_Dimension>
      </gmd:axisDimensionProperties>
      <gmd:cellGeometry>
        <gmd:MD_CellGeometryCode codeList="http://www.ngdc.noaa.gov/metadata/published/xsd/schema/resources/Codelist/gmxCodelists.xml#MD_CellGeometryCode" codeListValue="area">area</gmd:MD_CellGeometryCode>
      </gmd:cellGeometry>
      <gmd:transformationParameterAvailability>
        <gco:Boolean>true</gco:Boolean>
      </gmd:transformationParameterAvailability>
      <gmd:controlPointAvailability/>
      <gmd:orientationParameterAvailability/>
      <gmd:georeferencedParameters>
        <gco:Record xsi:type="gco:CharacterString_PropertyType">
          <gco:CharacterString>Vertical coordinates</gco:CharacterString>
        </gco:Record>
      </gmd:georeferencedParameters>
      <gmd:parameterCitation>
        <gmd:CI_Citation>
          <gmd:title>
            <gco:CharacterString>CF Conventions and Metadata</gco:CharacterString>
          </gmd:title>
          <gmd:date>
            <gmd:CI_Date>
              <gmd:date>
                <gco:Date>2017-08-01</gco:Date>
              </gmd:date>
              <gmd:dateType>
                <gmd:CI_DateTypeCode codeList="http://www.ngdc.noaa.gov/metadata/published/xsd/schema/resources/Codelist/gmxCodelists.xml#CI_DateTypeCode" codeListValue="lastUpdate">lastUpdate</gmd:CI_DateTypeCode>
              </gmd:dateType>
            </gmd:CI_Date>
          </gmd:date>
            <gmd:citedResponsibleParty>
              <gmd:CI_ResponsibleParty>
                <gmd:organisationName>
                  <gco:CharacterString>Climate and Forecast (CF) Metadata Conventions Organization</gco:CharacterString>
                </gmd:organisationName>
                <gmd:contactInfo>
                  <gmd:CI_Contact>
                    <gmd:onlineResource>
                      <gmd:CI_OnlineResource>
                        <gmd:linkage>
                          <gmd:URL>http://cfconventions.org/Data/cf-conventions/cf-conventions-1.7/cf-conventions.html#parametric-v-coord </gmd:URL>
                        </gmd:linkage>
                        <gmd:name> 
                            <gco:CharacterString>CF Conventions Specification</gco:CharacterString> 
                        </gmd:name> 
                        <gmd:description> 
                            <gco:CharacterString>Specification for CF-Conventions that describes coordinate calculations.</gco:CharacterString> 
                        </gmd:description> 
                        <gmd:protocol>
                          <gco:CharacterString>WWW:LINK</gco:CharacterString>
                        </gmd:protocol>
                        <gmd:applicationProfile>
                          <gco:CharacterString>web browser</gco:CharacterString>
                        </gmd:applicationProfile>
                        <gmd:name>
                          <gco:CharacterString/>
                        </gmd:name>
                        <gmd:description>
                          <gco:CharacterString/>
                        </gmd:description>
                        <gmd:function>
                          <gmd:CI_OnLineFunctionCode codeList="http://www.ngdc.noaa.gov/metadata/published/xsd/schema/resources/Codelist/gmxCodelists.xml#CI_OnLineFunctionCode" codeListValue="information">information</gmd:CI_OnLineFunctionCode>
                        </gmd:function>
                      </gmd:CI_OnlineResource>
                    </gmd:onlineResource>
                  </gmd:CI_Contact>
                </gmd:contactInfo>
                <gmd:role>
                  <gmd:CI_RoleCode codeList="http://www.ngdc.noaa.gov/metadata/published/xsd/schema/resources/Codelist/gmxCodelists.xml#CI_RoleCode" codeListValue="author">author</gmd:CI_RoleCode>
                </gmd:role>
            </gmd:CI_ResponsibleParty>
          </gmd:citedResponsibleParty>
        </gmd:CI_Citation>
      </gmd:parameterCitation>
    </gmd:MD_Georeferenceable>
```

* Insert DOI for the document under `<gmd:CI_Citation>` under `<gmd:identificationInfo>` for the data release itself. If DOI not known use a place holder (e.g. [[DOI_number]]) and replace it afterwards.
```
          <gmd:identifier>
            <gmd:MD_Identifier>
              <gmd:code>
                <gco:CharacterString>https://doi.org/10.5066/F7SB44QS</gco:CharacterString>
              </gmd:code>
            </gmd:MD_Identifier>
```
after e.g.
```
              <gmd:code>
                <gco:CharacterString>sand/usgs/Projects/BBLEH/run071tRX/00_dir_roms.ncml</gco:CharacterString>
              </gmd:code>
```
* Insert another `<gmd:citedResponsibleParty>` after `<gmd:citedResponsibleParty>` for organizations (e.g. ScienceBase as publisher) or other people
```
          <gmd:citedResponsibleParty>
            <gmd:CI_ResponsibleParty>
              <gmd:organisationName>
                <gco:CharacterString>U.S. Geological Survey</gco:CharacterString>
              </gmd:organisationName>
              <gmd:role>
                <gmd:CI_RoleCode codeList="http://www.ngdc.noaa.gov/metadata/published/xsd/schema/resources/Codelist/gmxCodelists.xml#CI_RoleCode" codeListValue="publisher">publisher</gmd:CI_RoleCode>
              </gmd:role>
            </gmd:CI_ResponsibleParty>
          </gmd:citedResponsibleParty>
          <gmd:otherCitationDetails>
            <gco:CharacterString>A selection of model output fields are also available at the USGS Oceanographic Data and Model Portal, https://cmgdata.usgsportals.net . </gco:CharacterString>
          </gmd:otherCitationDetails>
        </gmd:CI_Citation>
      </gmd:citation>
      <gmd:abstract>
        <gco:CharacterString>Simulation of hydrodynamic circulation in Barnegat Bay for the period from 03-01-2012 to 10-01-2012. The bathymetry of the model was based on the National Ocean Service Hydrographic Survey data, and updated with recent bathymetric measurements. At the landward end (western boundary), we specified point sources of freshwater in accordance with USGS streamflow measurements at 7 gauges, and a radiation boundary condition that allows tidal energy to propagate landward. On the seaward end, tidal water level and velocity amplitudes from the ADCIRC tidal database for the North Atlantic were applied. These were supplemented by the subtidal water level and subtidal barotropic velocity from the ESPreSSO model, which covers the Mid-Atlantic Bight at 6-kilometer resolution. At the ocean boundary, a combination of Chapman, Flather, and gradient boundary conditions were used. Salinity and temperature was also supplied by the ESPreSSO model. A radiation condition with nudging on a 6-hour timescale for tracers allowed for relaxation of the model solution relative to the forcing data, which prevented sharp gradients at the seaward boundary and subsequent oscillations in the solution. We applied meteorological forcing from North American Mesoscale Model at the ocean-atmosphere interface. The bulk flux parameterization routine was used with 3-hour wind velocity, air pressure, long and shortwave radiation, relative humidity, and rain inputs. For more details on the model set up see Defne and Ganju, 2015. Reference: Defne, Zafer, and Ganju, N. K., 2015, Quantifying the residence time and flushing characteristics of a shallow, back-barrier estuary: application of hydrodynamic and particle tracking models, Estuaries and Coasts, 38, 1719-1734</gco:CharacterString>
      </gmd:abstract>
      <gmd:purpose>
        <gco:CharacterString>This simulation was designed to provide hydrodynamic modeling results on a native grid and time step to support the scientific research on hydrodynamic circulation and water quality in Barnegat Bay. These model results may also be reused to support any prospective research work where appropriate.</gco:CharacterString>
      </gmd:purpose>
      <gmd:credit>
        <gco:CharacterString>Funding was provided by the Coastal and Marine Geology Program of the U.S. Geological Survey and the New Jersey Department of Environmental Protection. Assistance was provided by John Warner for numerical modeling, Jennifer Miselis and Brian Andrews for model grid. Hydrologic data were collected by the New Jersey Water Science Center of the U.S. Geological Survey </gco:CharacterString>
      </gmd:credit>
      <gmd:status>
        <gmd:MD_ProgressCode codeList="http://www.isotc211.org/2005/resources/Codelist/gmxCodelists.xml#MD_ProgressCode" codeListValue="completed" codeSpace="001">completed</gmd:MD_ProgressCode>
      </gmd:status>
```

* Include keywords under <gmd:MD_Keywords>
```
  <attribute name="keywords" value="Earth Science Services > Models > Ocean General Circulation Models (OGCM)/Regional Ocean Models, Earth Science Services > Models > Weather Research/Forecast Models, Earth Science > Oceans > Ocean Temperature > Potential Temperature, Earth Science > Oceans > Salinity/Density > Salinity, Earth Science > Oceans > Sea Surface Topography > Sea Surface Height, Earth Science > Oceans > Ocean Circulation > Ocean Currents"/>
  <attribute name="processing_level" type="String" value="The model results were compared against available water level, velocity, salinity and temperature measurements in the bay."/>
  <attribute name="locations" value="Continent > North America > United States Of America > New Jersey, Ocean > Atlantic Ocean > North Atlantic Ocean"/>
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

* Insert suggested citation under `<gmd:MD_LegalConstraints>` (after `</gmd:useLimitation>`)
```
          <gmd:otherConstraints>
            <gco:CharacterString>Please cite this as: Defne, Zafer, and Ganju, N.K., 2018, USGS Barnegat Bay Hydrodynamic Model for March-September 2012: U.S. Geological Survey data release, https://doi.org/10.5066/F7SB44QS</gco:CharacterString>
          </gmd:otherConstraints>
```
* Update `<gmd:citedResponsibleParty>` for CMG_Portal entity. **Note: Portal address may change)**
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

* Remove citation to Unidata Common Data Model from `<gmd:aggregationInfo>`

* Insert any additional citation (e.g. Larger work citation) as cross reference under `<gmd:aggregationInfo>` 
```
      <gmd:aggregationInfo>
        <gmd:MD_AggregateInformation>
                                               
                                     
          <gmd:aggregateDataSetName>
            <gmd:CI_Citation>
              <gmd:title>
                <gco:CharacterString>Toward a Comprehensive Water-Quality Modeling of Barnegat Bay: Development of ROMS to WASP Coupler</gco:CharacterString>
              </gmd:title>
              <gmd:date gco:nilReason="inapplicable"/>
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
            </gmd:CI_Citation>
          </gmd:aggregateDataSetName>
          <gmd:associationType>
            <gmd:DS_AssociationTypeCode codeList="http://www.ngdc.noaa.gov/metadata/published/xsd/schema/resources/Codelist/gmxCodelists.xml#DS_AssociationTypeCode"
                                              codeListValue="crossReference">crossReference</gmd:DS_AssociationTypeCode>
          </gmd:associationType>
          <gmd:initiativeType>
            <gmd:DS_InitiativeTypeCode codeList="http://www.ngdc.noaa.gov/metadata/published/xsd/schema/resources/Codelist/gmxCodelists.xml#DS_InitiativeTypeCode"
                                             codeListValue="process">process</gmd:DS_InitiativeTypeCode>
          </gmd:initiativeType>
        </gmd:MD_AggregateInformation>
      </gmd:aggregationInfo>

```

* Insert supplemantal information after </gmd:spatialRepresentationInfo> after </gmd:extent> before </gmd:MD_identificationInfo>
```
      <gmd:supplementalInformation>
        <gco:CharacterString>The model has  Arakawa C-grid type staggered grids for each of the following; grid cell centers, cell-edge mid-points, and corners. Grid cells are of irregular sizes but are rectangular with maximum orthogonality while conforming to the curvilinear shape of the grid. Generally, vector quantities such as velocity are calculated at cell edges, whereas the scalar quantities such as density are calculated at cell centers. Geospatial vertical resolution is variable due to the sigma coordinate system of the numerical model.</gco:CharacterString>
      </gmd:supplementalInformation>
      </gmd:MD_DataIdentification>
```
* Update <gmi:MI_CoverageDescription>
```
    <gmi:MI_CoverageDescription>
      <gmd:attributeDescription>
        <gco:RecordType>Grid Cell</gco:RecordType>
      </gmd:attributeDescription>
      <gmd:contentType>
        <gmd:MD_CoverageContentTypeCode codeList="http://www.ngdc.noaa.gov/metadata/published/xsd/schema/resources/Codelist/gmxCodelists.xml#MD_CoverageContentTypeCode" codeListValue="modelResult">modelResult</gmd:MD_CoverageContentTypeCode>
      </gmd:contentType>
      <gmd:dimension>

```
* Insert "inapplicable" for for values with no units. e.g.
```
          <gmd:descriptor>
            <gco:CharacterString>number of time-steps between the creation of history files</gco:CharacterString>
          </gmd:descriptor>
          <gmd:units gco:nilReason="inapplicable"/>
```
* Update the maintenance record
```
      <gmd:maintenanceNote>
        <gco:CharacterString>This record was translated from NcML using UnidataDD2MI.xsl Version 2.3.2. (2017-11-02T10:37:40.108-04:00) and revised manually (2018-01-01)</gco:CharacterString>
      </gmd:maintenanceNote>
```
