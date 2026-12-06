## Examining the Restoration of the Atlantic Rainforest in Pontal do Paranapanema, São Paulo, Brazil

![Morro do Diabo State Park](/portfolio_posts/IMG_4294.jpeg "Morro do Diabo State Park")

*View of preserved Atlantic Rainforest from the top of Morro do Diabo State Park, São Paulo (Captured by Hayden Simmons).*

### <ins>Introduction</ins>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This project seeks to examine the progression of rainforest restoration in Pontal do Paranapanema, São Paulo, led by the Instituto de Pesquisas Ecológicas (IPÊ) since 2002 (IPÊ 2023; Piccin 2017). In May 2026, I had the privilege of visiting this region to conduct research and participate in these restoration efforts alongside IPÊ. After getting hands-on experience in the field and getting to learn about the history of restoration in this region, I’ve used remotely sensed NDVI data and coding techniques to show how these efforts have progressed over time. This research can be used as an indicator of success for IPÊ's work in the Pontal region, and could be used to encourage similar restoration work in other degraded ecosystems around the world.

#### History of Land Degradation and Restoartion
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Pontal do Paranapanema, home to the Grand Pontal Reserve, was once dominated by dense semi-deciduous rainforests and cerrado (savannah) biomes, promoting extreme levels of biodiversity (Passos 2004; Chazdon et al. 2020). However, from the 1940s-60s, wealthy landowners acquired the majority of the lands from locals, clearing more than 240,000 hectares of reserved land for cattle farms and cropland (Passos 2004). Upon speaking to locals who have lived in this region, they revealed how destructive and violent this transition was. Many of the people I spoke to described the region during this time as a warzone, with locals arming themselves to fight back against the rich who were stealing their lands and using chemicals as intense as Agent Orange to destroy the rainforest. While there’s little to no literature supporting these claims, the vivid stories I heard from so many different people in this region would lead me to trust this information.
 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This degradation has resulted in this region being dominated by pasturelands to this day (Carrasco et al. 2020), putting the many species who occupied the native biomes under extreme threat. Many species in this region became endangered, such as the black lion tamarin, which then prompted the Instituto de Pesquisas Ecológicas (IPÊ) to step in for the sake of biodiversity conservation (Chazdon et al. 2020; IPÊ n.d.). This was supported by agrarian reform in the 1990s, in which the government redistributed lands to landless families who are now the ones conducting restoration and agroforestry work alongside IPÊ (Chazdon et al. 2020; Passos 2004). In 2002, IPÊ began their "Corridors of Life" project, which set out to restore patches of native rainforest and connect the region via wildlife corridors for various species (IPÊ 2023; Piccin 2017). In order to promote the economy of locals to encourage the maintenance of this restoration, IPÊ established community-managed nurseries that bolster local agroforestry and restoration simultaneously, generating both agricultural goods to sell as well as carbon credits (IPÊ 2023; Piccin 2017; Chazdon et al. 2020).

#### Research Question
How has IPÊ’s ongoing restoration of the Atlantic Rainforest in Pontal do Paranapanema, São Paulo, Brazil, progressed since efforts began into the modern day?

### <ins>Methods</ins>

#### Study Area
![Map of Pontal do Paranapanema vegetation types](/portfolio_posts/Carrasco_Fig1_HTML.webp)

*Map of Pontal do Paranapanema, São Paulo, Brazil, showing distribution of vegetation type and regional biomes. Reproduced from Carrasco et al. 2020.*

#### Data Acquisition
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The data used for this analysis were acquired by the MODIS Terra NDVI satellite (MOD13Q1 v6.1) at the 250m resolution. Images were acquired for each year's dry season (July-September) spanning from 2000-2026, and was accessed using the NASA AppEEARS website. A site map of the study area was created using coordinates gathered from a custom polygon made in geojson.io, and the basemap selected came from ESRI’s satellite imagery.
In order to highlight changes in vegetation to see how restoration is progressing, I created a series of maps and plots displaying changes in the study region’s NDVI over time. 

#### Mapping and Graphing Analysis
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A slider map of each year's median NDVI values was created by taking the median NDVI value across the 7 composite images collected during the dry season for each respective year, applying the calculated data to the study area map, then creating a clean transition between each year to show the variation in NDVI across each year from 2000-2026. A difference map was created to show the difference between pre- and post- restoration efforts by taking the mean NDVI of the pre-restoration years, 2000 and 2001, and the mean NDVI of the most recent years, 2025 and 2026, then subtracting the pre- values from the post- values and applying it to the map. A line plot of the mean NDVI values for each year was then generated by graphing each year's mean NDVI values using a rigid line to connect each point from 2000-2026 with years on the x-axis and NDVI on the y-axis, and marking the beginning of restoration in 2002 using a dashed line. An OLS trend line was then calculated and fit to mean NDVI values within the period of restoration, 2002-2026, again with years on the x-axis and mean NDVI on the y-axis.

### <ins>Results</ins>

#### Slider Map

<embed type="text/html" src="/portfolio_posts/pontal_ndvi_plots/pontal_ndvi_slider_map_fullres.html" width="800" height="800">

*Median dry-season (July–September) NDVI in from 2000 to 2026. Use the slider to view change over time, with darker green indicating denser vegetation. NDVI data collected from MODIS MOD13Q1, at 250m resolution (Didan 2021), Basemap from Esri Satellite Imagery (Eri n.d).*

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This slider map displays the median dry-season NDVI values of each respective year from 2000-2026 in order to get a clear visual evolution of how the vegetation cover of this region has evolved with restoration efforts. From this map, there is a clear development of rainforest patches and connecting corridors, particularly around the Paraná river and the largest portion of preserved Atlantic Rainforest, Morro do Diabo State Park. We can see a clear expansion and darkening of these rainforest patches and corridors, as well as a more consistent greening of the region over time, indicating that restoration efforts have been successful, and much of the degradation has halted. Additionally, the impact of broader climate trends, such as the documented 2010-2011 and 2021 severe droughts in this area (CPTEC/INPE 2010; Freitas et al. 2023) and the more recent impacts of 2026’s Super El Niño (NOAA Climate Prediction Center 2026), are very clear. There is a notable decline in NDVI from 2010-2011 and 2021 that is shown by more white coloring and light green, while the most recent years from 2024-2026 are much darker overall, highlighting the impact of both climate and restoration efforts in this region.

#### Difference Map

<embed type="text/html" src="/portfolio_posts/pontal_ndvi_plots/pontal_ndvi_difference_map.html" width="800" height="800">

*Change in mean dry-season NDVI between the pre-restoration (2000–2001) and most recent years (2025–2026). Green indicates an increase in vegetation, while pink indicates a decrease in vegetation. NDVI data collected from MODIS MOD13Q1, at 250m resolution (Didan 2021), Basemap from Esri satellite imagery (Esri n.d).*

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This map reveals the difference between mean NDVI values before restoration (2000-2001) and after years of restoration (2025-2026), with pink indicating a decline and green indicating an increase in vegetation. This reveals a similar trend to the slider map, as there are significant portions of dark green indicating dense rainforest patches with visible corridors between them, with the majority of this again being focused around the river and the state park. We also see a significant amount of dark green covering the region further North of the state park, highlighting how far spread these restoration efforts have become across this region, and thus the success of IPÊ’s project. While there is definitely more green than pink across the map, there are still notable patches of vegetative decline. These are likely cattle pastures that were more vegetated during the pre-restoration era that became less vegetated over time, rather than pieces of rainforest that were degraded, as lots of local efforts in this area have been dedicated to stopping the conversion to cattle pastures since IPÊ began its work. Additionally, the river itself appears to have a significant vegetative decline, which is most likely due to the satellite picking up on algae blooms, sediment transport, or difference in flooding between the two time periods, and is not indicative of broader NDVI trends in this area.

#### Line Plot

<embed type="text/html" src="/portfolio_posts/pontal_ndvi_plots/pontal_mean_ndvi_line_plot.html" width="800" height="800">

*Mean dry-season NDVI across Pontal do Paranapanema from 2000 to 2026. The dashed line marks the start of IPÊ's Corridors of Life restoration project in 2002 (IPÊ 2023). NDVI data collected from MODIS MOD13Q1, at 250m resolution (Didan 2021).*

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This line plot displays the mean NDVI values of each year from 2000-2026, with the start of restoration efforts in 2002 being marked by the dashed line. This plot does not have a clear consistent pattern, as there are significant dips and peaks that do not indicate any overall impact of restoration efforts for this region. The only suggestion I would make based of this plot in terms of the restoration work is that starting with an increase from a low in 2024, NDVI values have been at their highest levels consistently, which could indicate that restoration efforts have established a higher baseline NDVI in this region, though the influence of broader climatic trends must be considered as well. In fact, this line plot demonstrates the impacts of climate on NDVI values extremely well, and align with the findings of the slider map, as we see large dips during the known 2010-2011 and 2021 droughts (CPTEC/INPE 2010; Freitas et al. 2023), and significant peaks during this last season as we have been experiencing a Super El Nino (NOAA Climate Prediction Center 2026). This does not indicate that restoration has not had an impact in this region, rather, the 250m data resolution from the MODIS satellite is likely to coarse to pick up on the impacts of the corridors and patches, since they are fairly small compared to the entire study area. This indicates the effects of climate in the area are overshadowing the impacts of restoration on regional NDVI.

#### OLS Trend Line

![OLS trend line of dry-season NDVI](/portfolio_posts/pontal_ndvi_plots/pontal_ndvi_trend.jpeg)


*OLS linear Trend in mean dry-season NDVI during the restoration period (2002–2026). The near-flat slope shows no significant regional trend. NDVI data collected from MODIS MOD13Q1, at 250m resolution (Didan 2021).*

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This plot displays an OLS trend line fit to the mean NDVI values of each year during the period of restoration from 2002-2026. Similar to the line plot, this plot does not indicate any clear impact of restoration on this region's NDVI, as the trend line is almost entirely flat. Because of this, we cannot make any statistically significant claims about how successful restoration has been based on this line plot. This again does not mean that there has been no impact, instead it reveals the flaws of using an OLS model for this type of environmental research. The OLS model treats variations caused by outside influences like temperature and precipitation as random noise, and thus it can't separate the impacts of restoration from the influence of climate. Therefore, the flat trend line indicates restoration impacts being overshadowed by climatic influences, rather than no impact at all.

### <ins>Discussion</ins>
 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Overall, the findings of both the yearly NDVI slider map and the pre- to post-restoration NDVI difference map indicate that IPÊ’s restoration of rainforest patches and corridors across Pontal do Paranapanema have been very successful. Both maps demonstrate the thickening and expansion of these patches and corridors over time, implying that the model of community based agroforestry and restoration established by IPÊ has made significant progress since its beginning in 2002 (Chazdon et al. 2020;IPÊ 2023). Similarly, both maps show a halting in the degradation of existing forest, as neither shows known patches, such as Morro do Diabo State Park, losing vegetation over time.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;On the other hand, the mean yearly NDVI line plot and OLS trend line model did not yield significant results regarding the impacts of restoration on this region's overall NDVI. Neither showed noticeable impacts on the NDVI of this area over time as a result of restoration, but instead they demonstrate the stronger influence of regional climatic trends on vegetation. The impact of restoring corridors and patches on Pontal do Paranapanema’s total NDVI is overshadowed by climatic events like drought and wet years, though this is not an indication of a lack of impact. This overshadowing effect is likely a result of the MODIS satellite data being too coarse to pick up on the impacts of smaller area corridors and patch restoration when compared to the impacts of climate.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If this project had more time and a budget, I would most likely use a different satellite with a less coarse resolution, such as Landsat’s 30m resolution, in order to see the impacts of the patch and corridor restoration more clearly, as previous studies have done (Passos 2004; Carrasco et al. 2020). Additionally, I would like to acquire the polygons of specific corridors and patches so that the NDVI within the specific restoration zones can be compared throughout time, as well as to the area outside of these polygons.

### <ins>Conclusion</ins>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;In summary, IPÊ’s model of community-based restoration of the Atlantic rainforest in Pontal do Paranapanema has had very positive results, something I have now observed both in person in the field, and through remote sensing and coding practices. This implies that ecological restoration is not a hopeless effort in the face of industrialization, land degradation, and climate change. This region has gone from one of the most biodiverse in the world, to barren cattlelands (Passos 2004), and now, we are seeing its return to its former state of a healthy ecosystem. If similar community-based efforts were applied to different regions of the world and properly accounted for the specific socio-economic state of a region, perhaps we can see a similar recovery of diverse ecosystems across the globe.

### [GitHub Repository with Detailed Code](https://github.com/Haydensimm13/earth-analytics-final-project)

### <ins>References</ins>
 
* AppEEARS Team. 2026. Application for Extracting and Exploring Analysis Ready Samples (AppEEARS). Version [3.137]. NASA EOSDIS Land Processes Distributed Active Archive Center (LP DAAC), USGS/Earth Resources Observation and Science (EROS) Center, Sioux Falls, South Dakota, USA. Accessed November 18, 2026. https://appeears.earthdatacloud.nasa.gov.
* Carrasco, Rosana Amaral, Mayara Maezano Faita Pinheiro, José Marcato Junior, Rejane Ennes Cicerelli, Paulo Antônio Silva, Lucas Prado Osco, and Ana Paula Marques Ramos. 2020. "Land Use/Land Cover Change Dynamics and Their Effects on Land Surface Temperature in the Western Region of the State of São Paulo, Brazil." Regional Environmental Change 20 (3): 96. https://doi.org/10.1007/s10113-020-01664-z.
* Chazdon, Robin L., Laury Cullen, Suzana M. Padua, and Claudio Valladares Padua. 2020. "People, Primates and Predators in the Pontal: From Endangered Species Conservation to Forest and Landscape Restoration in Brazil's Atlantic Forest." Royal Society Open Science 7 (12): 200939. https://doi.org/10.1098/rsos.200939.
* CPTEC/INPE (Centro de Previsão de Tempo e Estudos Climáticos/Instituto Nacional de Pesquisas Espaciais). 2010. Climanálise: Boletim de Monitoramento e Análise Climática 25 (10), October 2010. Cachoeira Paulista: Instituto Nacional de Pesquisas Espaciais. https://dataserver.cptec.inpe.br/dataserver_clima/documentos/climanalise/boletim/2010/out10.pdf.
* Didan, Kamel. 2021. MODIS/Terra Vegetation Indices 16-Day L3 Global 250m SIN Grid V061. Distributed by NASA EOSDIS Land Processes Distributed Active Archive Center. https://doi.org/10.5067/MODIS/MOD13Q1.061.
* Esri. n.d. "World Imagery." ArcGIS Online basemap. Accessed November 2026. https://www.arcgis.com/home/item.html?id=10df2279f9684e4a9f6a7f08febac2a9.
* Freitas, Aline Araújo de, Michelle Simões Reboita, Vanessa Silveira Barreto Carvalho, Anita Drumond, Simone Erotildes Teleginski Ferraz, Benedito Cláudio da Silva, and Rosmeri Porfírio da Rocha. 2023. "Atmospheric and Oceanic Patterns Associated with Extreme Drought Events over the Paraná Hydrographic Region, Brazil." Climate 11 (1): 12. https://doi.org/10.3390/cli11010012.
* IPÊ – Instituto de Pesquisas Ecológicas. 2023. "Pontal do Paranapanema." Last modified November 30, 2023. https://ipe.org.br/en/pontal-do-paranapanema/.
* IPÊ – Instituto de Pesquisas Ecológicas. n.d. "IPÊ – Instituto de Pesquisas Ecológicas." Accessed November 12, 2026. https://ipe.org.br/en/.
* NOAA Climate Prediction Center. 2026. "ENSO Diagnostic Discussion." June 11, 2026. https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/enso_disc_jun2026/ensodisc.shtml.
* Passos, Messias Modesto dos. 2004. "A paisagem do Pontal do Paranapanema: uma apreensão geofotográfica." Acta Scientiarum. Human and Social Sciences 26 (1): 177–189. https://doi.org/10.4025/actascihumansoc.v26i1.1573.
* Piccin, Paula. 2017. "Atlantic Forest Corridors." IPÊ – Instituto de Pesquisas Ecológicas, March 9, 2017. https://ipe.org.br/en/category/projects/pontal/.
