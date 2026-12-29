# Renewable Energy Potential in Sunset Neighbourhood, Vancouver, BC

Kazi Adit Hossain · UBC ATSC 313 Renewable Energy Meteorology ePortfolio

[Introduction](#introduction) · [Precipitation Analysis](#precipitation-analysis) · [Wind Energy Analysis](#wind-energy-analysis) · [Solar Energy Analysis](#solar-energy-analysis) · [Summary and Recommendation](#summary-and-recommendation)

## Introduction

<p>I chose Sunset neighbourhood because I wanted to look at how renewable energy could work in a residential part of Vancouver. In this ePortfolio, I compare precipitation, wind, and solar energy for a typical house in the neighbourhood. The house is hypothetical, so the results are estimates rather than a design for a specific property.</p>
<h3>Location</h3>
<p>Sunset is in south Vancouver, roughly between Ontario Street and Knight Street and between 41st Avenue and the Fraser River. It is mainly residential, with detached houses, low-rise apartments, businesses, and busy streets such as Main Street and Fraser Street. I used 49.2156° N, 123.0908° W as a representative point near the centre of the neighbourhood.</p>
<p>The local setting matters for this project. Houses and trees can block sunlight and make wind more turbulent. The land also slopes south toward the Fraser River. Conditions at one roof could therefore be different from the neighbourhood-scale data used here.</p>
<p><em>Figure 1 below shows the study location and the approximate neighbourhood boundaries.</em></p>
<h3>Climate and electricity use</h3>
<p>Vancouver has mild, wet winters and drier summers. The 1991–2020 climate normal at Vancouver International Airport is 1,159.5 mm of precipitation per year. I used the airport station because it has a long record and is only about 7 km southwest of Sunset. It is more open than Sunset, so its wind data may be higher and less turbulent than the wind at a residential roof.</p>
<p>For comparison, BC Hydro gives about 10,000 kWh per year as an average household electricity use. I used 11.88 cents/kWh for electricity that is used directly in the home. Electricity exported by a new self-generation customer is valued at 10 cents/kWh under the rate that took effect on July 1, 2026.</p>
<h3>What I will compare</h3>
<ul>
<li>the monthly precipitation and the energy available from rain falling on a roof;</li>
<li>the local wind resource and a small wind turbine;</li>
<li>the monthly output and simple payback of a 4 kW solar PV system; and</li>
<li>which option makes the most sense for a home in Sunset.</li>
</ul>
<p>The three systems are not the same size, so the comparison is mainly about whether each resource is practical at this location.</p>
<h3>Sources</h3>
<ul>
<li><a href="https://vancouver.ca/news-calendar/sunset.aspx">City of Vancouver: Sunset</a></li>
<li><a href="https://vancouver.ca/files/cov/social-indicators-profile-sunset.pdf">City of Vancouver: Sunset Social Indicators Profile</a></li>
<li><a href="https://climate.weather.gc.ca/climate_normals/">Environment and Climate Change Canada: Canadian Climate Normals</a></li>
<li><a href="https://www.bchydro.com/powersmart/residential/tips-technologies/solar-panels.html">BC Hydro: Solar panels and household electricity use</a></li>
<li><a href="https://app.bchydro.com/accounts-billing/rates-energy-use/electricity-rates/residential-rates/customer-generation-rate-updates.html">BC Hydro: Customer generation rate updates</a></li>
</ul>

![Map highlighting Sunset in Vancouver](figures/01_sunset_location_map_pd.jpg)

<p><em>Figure 1. Sunset neighbourhood in Vancouver. The highlighted area shows the neighbourhood’s approximate boundaries.</em><br>Map: Arnold C, <a href="https://commons.wikimedia.org/wiki/File:Vancouver_Sunset.jpg">Wikimedia Commons</a> (public domain).</p>

## Precipitation Analysis

<p>I used the 1991–2020 climate normals from Vancouver International Airport to describe precipitation near Sunset. The station is not in the neighbourhood, so the values should be treated as a regional estimate rather than rain measured on the selected roof.</p>
<h3>Monthly precipitation</h3>
<table>
<tbody>
<tr>
<th>Month</th>
<th>Jan</th>
<th>Feb</th>
<th>Mar</th>
<th>Apr</th>
<th>May</th>
<th>Jun</th>
<th>Jul</th>
<th>Aug</th>
<th>Sep</th>
<th>Oct</th>
<th>Nov</th>
<th>Dec</th>
</tr>
<tr>
<th>Precipitation (mm)</th>
<td>174.0</td>
<td>90.8</td>
<td>106.4</td>
<td>85.5</td>
<td>59.1</td>
<td>51.1</td>
<td>34.1</td>
<td>36.1</td>
<td>51.9</td>
<td>123.9</td>
<td>174.6</td>
<td>172.2</td>
</tr>
</tbody>
</table>
<p>The annual total is <strong>1,159.5 mm</strong>. November is the wettest month and July is the driest. About 56% of the yearly precipitation falls from October through February. This wet-winter and dry-summer pattern is clear in Figure 2 below. The displayed monthly values sum to 1,159.7 mm. The calculation uses the published annual normal of 1,159.5 mm.</p>
<h3>Energy from rain falling on a roof</h3>
<p>For this estimate, I assumed a 100 m² roof, 80% collection efficiency, 5 m of vertical head, and 50% turbine-generator efficiency. These are assumed values for a hypothetical house, not measurements from a property in Sunset.</p>
<h4>1. Collected water</h4>
<p><strong>Equation:</strong> collected volume = precipitation × roof area × collection efficiency</p>
<p><strong>Substitution:</strong> 1.1595 m × 100 m² × 0.80</p>
<p><strong>Result:</strong> collected volume = <strong>92.76 m³/year</strong></p>
<p>This is the amount of rainwater that could reach the turbine after allowing for losses from the roof and gutter system.</p>
<h4>2. Electrical energy</h4>
<p><strong>Equation:</strong> E = ρghVη</p>
<p><strong>Substitution:</strong> E = 1,000 kg/m³ × 9.81 m/s² × 5 m × 92.76 m³ × 0.50</p>
<p><strong>Result:</strong> E = 2,274,939 J</p>
<p>Converting joules to kilowatt-hours:</p>
<p>2,274,939 J ÷ 3,600,000 J/kWh = <strong>0.632 kWh/year</strong></p>
<h4>3. Value of the electricity</h4>
<p>0.632 kWh × $0.1188/kWh = <strong>$0.08 per year</strong></p>
<p>The result is very small because a house provides little vertical head and the roof only collects a limited volume of water.</p>
<h3>Could a creek work instead?</h3>
<p>A rural property with a year-round creek and a large elevation drop could have useful micro-hydro potential. A proper study would need measured flow in different seasons, net head, pipe losses, fish habitat information, and permits. Sunset is an urban neighbourhood, and I did not identify a private creek at the study location. I therefore kept this part qualitative instead of inventing flow and head values.</p>
<h3>Conclusion</h3>
<p>Sunset receives plenty of rain, but the rooftop calculation produces less than 1 kWh per year. Rainwater collection could still be useful for gardening, but rooftop micro-hydro is not a realistic source of household electricity here.</p>
<h3>Sources</h3>
<ul>
<li><a href="https://climate.weather.gc.ca/climate_normals/results_1991_2020_e.html?climate_id=1108395">ECCC: Vancouver International Airport 1991–2020 Climate Normals</a></li>
<li><a href="https://www.eoas.ubc.ca/courses/atsc313/home/faqs.html">UBC ATSC 313 FAQs</a></li>
<li><a href="https://app.bchydro.com/accounts-billing/rates-energy-use/electricity-rates/residential-rates.html">BC Hydro: Residential rates</a></li>
</ul>

![Monthly precipitation at Vancouver International Airport](figures/02_monthly_precipitation_matplotlib.png)

<p><em>Figure 2. Monthly precipitation at Vancouver International Airport. November is the wettest month and July is the driest.</em><br><a href="https://climate.weather.gc.ca/climate_normals/results_1991_2020_e.html?climate_id=1108395">Environment and Climate Change Canada, 1991–2020 Canadian Climate Normals, Climate ID 1108395.</a></p>

![Rain in Vancouver](figures/03_vancouver_rain_ccby2.jpg)

<p><em>Figure 3. Rain in Vancouver, shown as an example of local weather conditions.</em><br><a href="https://commons.wikimedia.org/wiki/File:Vancouver_BC_rain.jpg">Tom Harpel, Wikimedia Commons (CC BY 2.0).</a></p>

[CC BY 2.0 license](https://creativecommons.org/licenses/by/2.0/)

## Wind Energy Analysis

<p>Wind turbines produce more power when the wind is faster. This matters because wind power depends on wind speed cubed. In Sunset, buildings and trees also slow the wind and create turbulence near roof level.</p>
<h3>Wind conditions near Sunset</h3>
<p>At the study point (49.2156° N, 123.0908° W), the Global Wind Atlas gives a mean wind speed of about <strong>2.91 m/s</strong> and a mean power density of <strong>36 W/m²</strong> at 10 m. This is a fairly weak wind resource. The atlas is useful for an initial estimate, but it does not represent every building or tree in the neighbourhood.</p>
<p>The airport data show that winter is windier and summer is calmer. Since the airport is open and exposed, I would expect many residential sites in Sunset to be less windy and more turbulent.</p>
<table>
<tbody>
<tr>
<th>Month</th>
<th>Jan</th>
<th>Feb</th>
<th>Mar</th>
<th>Apr</th>
<th>May</th>
<th>Jun</th>
<th>Jul</th>
<th>Aug</th>
<th>Sep</th>
<th>Oct</th>
<th>Nov</th>
<th>Dec</th>
</tr>
<tr>
<th>Wind speed (m/s)</th>
<td>2.86</td>
<td>2.77</td>
<td>2.50</td>
<td>2.15</td>
<td>1.79</td>
<td>1.70</td>
<td>1.43</td>
<td>1.39</td>
<td>1.61</td>
<td>2.15</td>
<td>2.82</td>
<td>3.04</td>
</tr>
</tbody>
</table>
<h3>Example turbine</h3>
<p>I used the Primus AIR 40 as a real small-wind example. It has a 1.17 m rotor diameter, a published swept area of 1.07 m², and a startup speed of 3.1 m/s. The manufacturer estimates about 40 kWh per month at a much stronger average wind speed of 5.8 m/s. A Canadian retailer listed the turbine, controller, and 27 ft tower kit for $2,679.99 CAD, before pipe, electrical work, permits, and installation.</p>
<h4>1. Rotor swept area</h4>
<p><strong>Equation:</strong> A = πr²</p>
<p><strong>Substitution:</strong> A = π(1.17 m ÷ 2)²</p>
<p><strong>Result:</strong> A = <strong>1.075 m²</strong>, which agrees with the published 1.07 m².</p>
<h4>2. Simplified power estimate</h4>
<p>I used air density ρ = 1.225 kg/m³, area A = 1.07 m², wind speed V = 2.91 m/s, and an assumed power coefficient Cp = 0.25.</p>
<p><strong>Equation:</strong> P = 0.5ρAV³Cp</p>
<p><strong>Substitution:</strong> P = 0.5 × 1.225 × 1.07 × (2.91)³ × 0.25</p>
<p><strong>Result:</strong> P = <strong>4.04 W</strong></p>
<p>If this power were constant for one year:</p>
<p>0.00404 kW × 8,760 h = <strong>35.4 kWh/year</strong></p>
<p>35.4 kWh × $0.1188/kWh = <strong>$4.20 per year</strong></p>
<p>This is only a rough physics estimate, not a production forecast. Cubing the average wind speed is not the same as averaging the wind speed cubed. A reliable estimate would need a wind-speed distribution, measurements at tower height, and the turbine power curve. The atlas mean of 2.91 m/s is also below the turbine's 3.1 m/s startup speed.</p>
<h3>Practical issues</h3>
<ul>
<li>A turbine needs to be well above nearby roofs and trees to reach smoother wind.</li>
<li>A tower needs space, structural design, setbacks, and permits.</li>
<li>Noise, vibration, maintenance, and effects on neighbours would need to be considered.</li>
<li>Using the rough $4.20/year value, the equipment-only payback would be more than 600 years.</li>
</ul>
<h3>Conclusion</h3>
<p>The seasonal wind pattern is useful to see, but the resource is too weak for a typical Sunset home. Small wind would only be worth reconsidering if a particular property could support a tall tower and measured wind speeds were much higher than this neighbourhood estimate.</p>
<h3>Sources</h3>
<ul>
<li><a href="https://globalwindatlas.info/">Global Wind Atlas</a></li>
<li><a href="https://globalwindatlas.info/about/faq">Global Wind Atlas FAQ</a></li>
<li><a href="https://weatherspark.com/y/145203/Average-Weather-at-Vancouver-International-Airport-British-Columbia-Canada-Year-Round">WeatherSpark: Vancouver International Airport wind climatology</a></li>
<li><a href="https://www.airwindpower.com/air-40-turbine/">Primus AIR 40 specifications</a></li>
<li><a href="https://thecabindepot.ca/products/primus-wind-power-air-40-control-panel-27-tower-kit-1">Cabin Depot: AIR 40 tower kit</a></li>
</ul>

![Monthly mean wind speed at Vancouver International Airport](figures/04_monthly_wind_speed_matplotlib.png)

<p><em>Figure 4. Monthly mean wind speed at Vancouver International Airport. Mean speeds are highest in winter.</em><br><a href="https://weatherspark.com/y/145203/Average-Weather-at-Vancouver-International-Airport-British-Columbia-Canada-Year-Round">WeatherSpark, Vancouver International Airport climate averages.</a></p>

![Small wind turbine on Hornby Island, BC](figures/05_hornby_wind_turbine_ccbysa2.jpg)

<p><em>Figure 5. A small wind turbine on Hornby Island, BC, shown as an example of a small-wind installation.</em><br><a href="https://commons.wikimedia.org/wiki/File:Wind_turbine_on_Hornby_Island.jpg">Daryl Mitchell, Wikimedia Commons (CC BY-SA 2.0).</a></p>

[CC BY-SA 2.0 license](https://creativecommons.org/licenses/by-sa/2.0/)

## Solar Energy Analysis

<p>Solar panels produce less electricity during Vancouver's cloudy winter and much more during the longer, drier days of summer. Unlike a wind turbine, panels can also be installed directly on a suitable roof without a tower.</p>
<h3>Solar resource at the study point</h3>
<p>The Global Solar Atlas gives annual global horizontal irradiation of <strong>1,271.3 kWh/m²</strong> for the Sunset study point. Irradiation on a surface at the optimum angle is <strong>1,518.3 kWh/m²</strong>. The suggested fixed orientation is a 37° tilt facing south.</p>
<p>The atlas small-residential model gives an annual specific yield of <strong>1,224 kWh for each installed kW</strong>. This is a model result, not a shade survey of a real roof.</p>
<h3>Example 4 kW system</h3>
<p>A system of about nine Canadian Solar 450 W panels would have a DC capacity of 4.05 kW. I rounded this to 4.00 kW for the calculations. Each panel is 1.762 m by 1.134 m and has a listed efficiency of 22.5%. BC Hydro suggests about 7–8 m² of unobstructed roof area per installed kW, so this system would need roughly 28–32 m² after allowing for access and setbacks.</p>
<h4>1. Annual electricity production</h4>
<p><strong>Equation:</strong> annual energy = system capacity × specific yield</p>
<p><strong>Substitution:</strong> 4.00 kW × 1,224 kWh/kW/year</p>
<p><strong>Result:</strong> annual energy = <strong>4,896 kWh/year</strong></p>
<p>This is about 49% of the 10,000 kWh/year household benchmark.</p>
<h4>2. Monthly production</h4>
<table>
<tbody>
<tr>
<th>Month</th>
<th>Jan</th>
<th>Feb</th>
<th>Mar</th>
<th>Apr</th>
<th>May</th>
<th>Jun</th>
<th>Jul</th>
<th>Aug</th>
<th>Sep</th>
<th>Oct</th>
<th>Nov</th>
<th>Dec</th>
</tr>
<tr>
<th>Energy (kWh)</th>
<td>200.5</td>
<td>286.7</td>
<td>391.1</td>
<td>499.3</td>
<td>562.1</td>
<td>545.0</td>
<td>634.9</td>
<td>588.8</td>
<td>477.5</td>
<td>331.1</td>
<td>212.0</td>
<td>168.9</td>
</tr>
</tbody>
</table>
<p>July has the highest estimated output and December has the lowest. The displayed monthly values add to about 4,898 kWh because they are rounded. I used the atlas annual value of 4,896 kWh in the financial calculation.</p>
<h4>3. Cost and annual value</h4>
<p>BC Hydro gives an average installed solar cost of about $2,500/kW, with a typical range of $2,000–$3,000/kW.</p>
<p><strong>Estimated cost:</strong> 4 kW × $2,500/kW = <strong>$10,000</strong></p>
<p>The current residential rebate is $1,000/kW, up to 50% of the project cost and a maximum of $5,000. If this project met the rules, the estimated rebate would be $4,000 and the remaining cost would be $6,000.</p>
<p>For the value calculation, I assumed that 60% of the solar electricity is used in the home and 40% is exported.</p>
<p><strong>Used in the home:</strong> 4,896 kWh × 0.60 × $0.1188/kWh = $348.99/year</p>
<p><strong>Exported:</strong> 4,896 kWh × 0.40 × $0.10/kWh = $195.84/year</p>
<p><strong>Total estimated value:</strong> $348.99 + $195.84 = <strong>$544.83/year</strong></p>
<h4>4. Simple payback</h4>
<p><strong>Before rebate:</strong> $10,000 ÷ $544.83/year = <strong>18.4 years</strong></p>
<p><strong>After the assumed rebate:</strong> $6,000 ÷ $544.83/year = <strong>11.0 years</strong></p>
<p>This simple payback does not include financing, maintenance, inverter replacement, changes in electricity prices, taxes, or gradual panel degradation.</p>
<h3>Limits of the estimate</h3>
<ul>
<li>Trees, nearby buildings, roof direction, and roof condition could change the output.</li>
<li>The house would need structural and electrical checks, permits, and BC Hydro approval.</li>
<li>The rebate is not guaranteed.</li>
<li>The actual split between electricity used in the home and exported to the grid depends on the household's hourly demand.</li>
</ul>
<h3>Conclusion</h3>
<p>Solar is the first option in this project that produces a meaningful amount of electricity. A suitable 4 kW system could supply about half of the household benchmark and has an estimated 11-year simple payback if the current rebate is available.</p>
<h3>Sources</h3>
<ul>
<li><a href="https://globalsolaratlas.info/detail?c=49.215579,-123.09082,12&amp;s=49.215579,-123.09082&amp;m=site&amp;pv=small,180,37,1">Global Solar Atlas: Sunset study point</a></li>
<li><a href="https://www.bchydro.com/powersmart/residential/tips-technologies/solar-panels.html">BC Hydro: Solar panels</a></li>
<li><a href="https://app.bchydro.com/accounts-billing/electrical-connections/customer-generation/solar-battery-rebates.html">BC Hydro: Solar rebates</a></li>
<li><a href="https://app.bchydro.com/accounts-billing/rates-energy-use/electricity-rates/residential-rates/customer-generation-rate-updates.html">BC Hydro: Customer generation rate</a></li>
<li><a href="https://www.canadiansolar.com/wp-content/uploads/sites/3/2026/01/CS-Datasheet-TOPHiKu6_All-Black_CS6.2-48TM-H_v1.0C25_F23_D1_NA-1.pdf">Canadian Solar: 450 W panel data sheet</a></li>
</ul>

![Estimated monthly generation from a 4 kW rooftop solar system](figures/06_monthly_solar_generation_matplotlib.png)

<p><em>Figure 6. Estimated monthly electricity generation from a 4 kW rooftop solar PV system at the Sunset study location.</em><br><a href="https://globalsolaratlas.info/detail?c=49.215579,-123.09082,12&amp;s=49.215579,-123.09082&amp;m=site&amp;pv=small,180,37,1">Global Solar Atlas small-residential model.</a></p>

![Solar panel array on Lasqueti Island, BC](figures/07_lasqueti_solar_array_ccby3.jpg)

<p><em>Figure 7. A solar PV array on Lasqueti Island, BC, shown as an example of a local installation.</em><br><a href="https://commons.wikimedia.org/wiki/File:Solar_Panel_Array_-_panoramio.jpg">Kiwibirdman, Wikimedia Commons (CC BY 3.0).</a></p>

[CC BY 3.0 license](https://creativecommons.org/licenses/by/3.0/)

## Summary and Recommendation

<p>I compared rooftop rainwater micro-hydro, a small wind turbine, and a 4 kW solar PV system for the same Sunset study area. The table below summarizes the results.</p>
<h3>Comparison of the three options</h3>
<table>
<tbody>
<tr>
<th>Option</th>
<th>Estimated annual electricity</th>
<th>Estimated annual value</th>
<th>Cost used</th>
<th>Simple payback</th>
</tr>
<tr>
<td>Rooftop rainwater</td>
<td>0.632 kWh</td>
<td>$0.08</td>
<td>Not estimated</td>
<td>Not meaningful</td>
</tr>
<tr>
<td>AIR 40 small wind</td>
<td>35.4 kWh*</td>
<td>$4.20*</td>
<td>$2,679.99 equipment kit</td>
<td>More than 600 years*</td>
</tr>
<tr>
<td>4 kW solar PV</td>
<td>4,896 kWh</td>
<td>$544.83</td>
<td>$10,000 before rebate; $6,000 after assumed rebate</td>
<td>18.4 years before rebate; 11.0 years after rebate</td>
</tr>
</tbody>
</table>
<p><small>*The wind result is a simplified estimate based on the mean wind speed, not a full production forecast. The systems are also different sizes, so this is not a direct comparison of equal investments.</small></p>
<h3>What the results mean for Sunset</h3>
<p><strong>Rainwater:</strong> Vancouver is rainy, but a house roof does not collect enough water or provide enough vertical head to generate useful electricity. Rainwater collection would be more useful for irrigation than power generation.</p>
<p><strong>Wind:</strong> The winter wind resource is stronger than the summer resource, but the annual average is still low. Buildings and trees in Sunset would add turbulence, and a tall tower would be difficult to fit on many residential properties.</p>
<p><strong>Solar:</strong> The solar estimate is much larger than the other two results. A suitable roof could produce about 4,896 kWh per year, or roughly half of the household electricity benchmark. Shade and roof direction would still need to be checked for a real house.</p>
<h3>Recommendation</h3>
<p>Based on these calculations, I would choose rooftop solar for a typical home in Sunset. It produces a useful amount of electricity without needing a tower or a flowing water source. With the assumptions used here, the simple payback is about 11 years after the current rebate.</p>
<p>Before installing a system, the homeowner would still need a shade assessment, a structural check, BC Hydro approval, and contractor quotes. I would not recommend rooftop micro-hydro for electricity. I would only reconsider small wind if measurements from a specific property showed much stronger wind than the neighbourhood estimate.</p>
<h3>What I learned</h3>
<p>The main thing I learned is that having a renewable resource nearby does not automatically make it useful for a house. Sunset has a lot of rain, but very little hydro energy is available from one roof. Wind power depends strongly on wind speed and on the local obstacles around the turbine. Solar was easier to match to a residential setting, although its value still depends on shading, household demand, and the rate paid for exported electricity.</p>
<p><em>Figure 8 below compares the estimated annual electricity from the three options. The wind bar should be read as a rough benchmark rather than a detailed forecast.</em></p>
<h3>Sources</h3>
<ol>
<li><a href="https://www.eoas.ubc.ca/courses/atsc313/home/eportfolio.html">UBC ATSC 313 ePortfolio instructions</a></li>
<li><a href="https://www.eoas.ubc.ca/courses/atsc313/home/evaluation.html">UBC ATSC 313 evaluation and rubric</a></li>
<li><a href="https://vancouver.ca/news-calendar/sunset.aspx">City of Vancouver: Sunset</a></li>
<li><a href="https://climate.weather.gc.ca/climate_normals/">Environment and Climate Change Canada: Climate Normals</a></li>
<li><a href="https://globalwindatlas.info/">Global Wind Atlas</a></li>
<li><a href="https://globalsolaratlas.info/">Global Solar Atlas</a></li>
<li><a href="https://www.bchydro.com/powersmart/residential/tips-technologies/solar-panels.html">BC Hydro: Solar panels</a></li>
<li><a href="https://app.bchydro.com/accounts-billing/electrical-connections/customer-generation/solar-battery-rebates.html">BC Hydro: Solar rebates</a></li>
<li><a href="https://app.bchydro.com/accounts-billing/rates-energy-use/electricity-rates/residential-rates/customer-generation-rate-updates.html">BC Hydro: Customer generation rates</a></li>
<li><a href="https://www.airwindpower.com/air-40-turbine/">Primus AIR 40</a></li>
</ol>

![Estimated annual electricity for the three scenarios](figures/08_annual_energy_comparison_matplotlib.png)

<p><em>Figure 8. Estimated annual electricity from rooftop rainwater, small wind and 4 kW solar PV. The horizontal axis is logarithmic.</em><br>Sources: resource data and calculations cited above.</p>
