Definitions on exposure, hazard and vulnerability are gathered from UNDRR Terminology, and modified based on their use in web-app.
# Exposure
The situation of people, infrastructure, housing, production capacities and other tangible human assets located in hazard-prone areas.

Annotation: Measures of exposure can include the number of people or types of assets in an area. These can be combined with the specific vulnerability and capacity of the exposed elements to any particular hazard to estimate the quantitative risks associated with that hazard in the area of interest.

In web-app, we model exposure both physical and social elements at risk. Physical elements are the buildings, road networks and power networks. Social elements are households and individuals. One unique aspect of the exposure model in web-app, is the modelling of the relation of social assets with physical assets. By that, we are able to model, which individual is using which building, which workplace, and/or which school (if applicable).

# Hazard
A process, phenomenon or human activity that may cause loss of life, injury or other health impacts, property damage, social and economic disruption or environmental degradation.

Annotations: Hazards may be natural, anthropogenic or socionatural in origin. Natural hazards are predominantly associated with natural processes and phenomena. Anthropogenic hazards, or human-induced hazards, are induced entirely or predominantly by human activities and choices. This term does not include the occurrence or risk of armed conflicts and other situations of social instability or tension which are subject to international humanitarian law and national legislation. Several hazards are socionatural, in that they are associated with a combination of natural and anthropogenic factors, including environmental degradation and climate change.

Hazards may be single, sequential or combined in their origin and effects. Each hazard is characterized by its location, intensity or magnitude, frequency and probability. Biological hazards are also defined by their infectiousness or toxicity, or other characteristics of the pathogen such as dose-response, incubation period, case fatality rate and estimation of the pathogen for transmission.

Multi-hazard means (1) the selection of multiple major hazards that the country faces, and (2) the specific contexts where hazardous events may occur simultaneously, cascadingly or cumulatively over time, and taking into account the potential interrelated effects.

Hazards include (as mentioned in the Sendai Framework for Disaster Risk Reduction 2015-2030, and listed in alphabetical order) biological, environmental, geological, hydrometeorological and technological processes and phenomena.

Biological hazards are of organic origin or conveyed by biological vectors, including pathogenic microorganisms, toxins and bioactive substances. Examples are bacteria, viruses or parasites, as well as venomous wildlife and insects, poisonous plants and mosquitoes carrying disease-causing agents.

Environmental hazards may include chemical, natural and biological hazards. They can be created by environmental degradation or physical or chemical pollution in the air, water and soil. However, many of the processes and phenomena that fall into this category may be termed drivers of hazard and risk rather than hazards in themselves, such as soil degradation, deforestation, loss of biodiversity, salinization and sea-level rise.

Geological or geophysical hazards originate from internal earth processes. Examples are earthquakes, volcanic activity and emissions, and related geophysical processes such as mass movements, landslides, rockslides, surface collapses and debris or mud flows. Hydrometeorological factors are important contributors to some of these processes. Tsunamis are difficult to categorize: although they are triggered by undersea earthquakes and other geological events, they essentially become an oceanic process that is manifested as a coastal water-related hazard.

Hydrometeorological hazards are of atmospheric, hydrological or oceanographic origin. Examples are tropical cyclones (also known as typhoons and hurricanes); floods, including flash floods; drought; heatwaves and cold spells; and coastal storm surges. Hydrometeorological conditions may also be a factor in other hazards such as landslides, wildland fires, locust plagues, epidemics and in the transport and dispersal of toxic substances and volcanic eruption material.

Technological hazards originate from technological or industrial conditions, dangerous procedures, infrastructure failures or specific human activities. Examples include industrial pollution, nuclear radiation, toxic wastes, dam failures, transport accidents, factory explosions, fires and chemical spills. Technological hazards also may arise directly as a result of the impacts of a natural hazard event.

In web-app, as of now, earthquake and flood hazards are considered in impact computation.

# Vulnerability
The conditions determined by physical, social, economic and environmental factors or processes which increase the susceptibility of an individual, a community, assets or systems to the impacts of hazards.

# Metrics 

**Metric 1: Number of workers unemployed**

It denotes the number of invidivuals who lost their jobs based on any of the following conditions:

* the associated workplace is damaged beyond a threshold
* the associated workplace has lost electricity
* the associated workplace can not be reached from the building that the individual lives in via
transportation network.

**Metric 2: Number of children with no access to education**

Similar to the first metrics but individual here refers to individuals associated with a school.
This metric takes place when any of the following conditions holds:

* the school is damaged beyond a threshold
* the school has lost electricity
* the school can not be reached from the building that the individual lives in via
transportation network.

**Metric 3: Number of households with no access to hospital**

The number of households who lost its access to its associated hospital.
Access is lost when any of the following conditions hold:

* the damage state of the associated hospital is beyond a threshold
* the associated hospital is inaccessible via transportation network
* the associated hospital has no electricity

**Metric 4: Number of individuals with no access to hospital**

This metric is very similar to metric 3 except individual-hospital association
is used. In this metric, individual-hospital association is built upon household-hospital association.
An individual is said to lost his/her access to hospital when any of the conditions hold:

* the damage state of the associated hospital is beyond a threshold
* the associated hospital is inaccessible via transportation network
* the associated hospital has no electricity

**Metric 5: Number of households displaced**
It is direct result of building damage state. If a building is damaged, then the households in it are also
damaged.

**Metric 6: Number of homeless individuals**

It is derived from metric 5.

**Metric 7: Population displacement**

An individual is assumed to be displaced when any of the following conditions hold:

At least X of the following assets either suffer direct damage, cannot be reached via the transportation network (applies to all except residential buildings), or have no electricity:

* the individual's residence, workplace, school, or associated hospital

where X is the population displacement consensus parameter which can be adjusted in the settings with a default value of 2. 

To get a better understanding of the metric definition, let's provide a few example scenarios:

**Scenario 1 [consensus parameter:2]**
Let's suppose we have executed building + road + power network together and the following individual is not associated with school or workplace. The individual's household is damaged and lost power due to hazard. Household's associated hospital is damaged and not reachable from the individual's building. Hospital has also lost power. To decide the population displacement, we analyze the situation under three separate categories: direct impact, inaccessibility and power loss. In each category, we count the number of failures. Under the direct impact category, failure means "damaged" whereas in the second category it refers to inaccessibility. In the third one, it refers to power lost.
If the number of failures is larger than equal to consensus parameter (which we select 2 in this scenario), we reach a consensus. If in any category, a consensus is achieved, then we assume the individual is displaced.

| Category                    | Household  | Hospital     | School | Workplace             | failure count | Consensus Achieved |
|-----------------------------|------------|--------------|--------|-----------------------|---------------|--------------------|
| 1) Direct Impact            |   damaged  |    damaged   |   NA   |           NA          |       2       |        Yes         |
| 2) Inaccessibility via Road |     NA     | inaccessible |   NA   |           NA          |       1       |         No         |
| 3) Electrical Power Loss    | lost power |   has power  |   NA   |           NA          |       1       |         No         |
|                             |            |              |        |                       |Displacement Decision |      displaced     |

**Scenario 2 [consensus parameter:3]**
This time, we only use building exposure and set the consensus parameter as 3. Suppose both household and hospital is damaged. Since we don't use road and power network exposure those categories are not used in the metric. Moreover since the consensus parameter is 3, even if the individual's household and hospital is damaged, then the individual is not assumed to be displaced. Therefore, it is advised to choose the consensus parameter carefully by considering the exposure types used in the analysis.

| Category                    | Household  | Hospital     | School | Workplace             | failure count | Consensus Achieved |
|-----------------------------|------------|--------------|--------|-----------------------|---------------|--------------------|
| 1) Direct Impact            |   damaged  |    damaged   |   NA   |           NA          |       2       |         No          |
| 2) Inaccessibility via Road |     NA     |       NA     |   NA   |           NA          |       0       |         No         |
| 3) Electrical Power Loss    |     NA     |       NA     |   NA   |           NA          |       0       |         No         |
|                             |            |              |        |                       |Displacement Decision |   not-displaced     |

**Metric 8: Casualty**

This metric is calculated on building-level context meaning that it is directly
related to the damage state of each building and the number of residents in that
building. 

## Metrics under Monte-Carlo
When the hazard scenario is run with different random realizations such as landslide calculations,
then the impact metrics are calculated by taking average of all simulations which lead to non-integer
impact metrics.

# Policies:

**Policy 1: Land and tenure security program**

When this policy applied, the code levels of the residential buildings are set to higher standards 
which effectively reduces the damage states during hazard simulations. Since this policy only changes
the code levels, the computing engine is required to run again whevener this policy is applied.

There could be cases where the damage curves used to assess the vulnerability do not depend on code levels.
Flood damage curves, for instance, fall into this category. In such a case, we opt to increase the
height of buildings by addingt two storeys to work witk more suppressed damage curves.
Please note that, the scope of this change is only a temporary one and is bound only to flood damage calculation. 

**Policy 2: State-led upgrading/retrofitting of low-income/informal housing**

When applied, this policy increase the code level of the buildings located in low income A and B zones.
This effectively reduces the damage states, and hence several impact metrics, starting from building-level
metrics. 

Similar to policy 1, if the code level is not used in damage assessment other features are used 
to increase the stability of the structure. For instance, for flood calculations, the height of the structures
are increased by 2 storeys.

**Policy 3: Robust investment in WASH (water, sanitation and hygiene) and flood-control infrastructure**

When applied the expected outcome is exposure and Social Vulnerability reduction - decreased diseases, 
casualties and other losses and damages in the event of floods due to better water and sewage management. 

Since the effect of this policy is very dramatic, 6 storeys are added.

**Policy 4: Investments in road networks and public spaces through conventional paving**

Expected outcome: Exposure reduction - better mobility and more escape routes during hazard events. 
Since the transportation network analysis is not done yet, we choose to improve the special
facilities to mimic the stability of road networks.  In other works for flood hazard type, we decrese 
the damage curve value for special facilities by increasing the height of the structures.

**Policy 5: Shelter Law - All low-income and informal settlements should have physical and free access to community centres and shelters**

Expected outcome: Social Vulnerability reduction - reducing the effects of displacement and other issues such as food insecurity. 
Concerns: Implementation/Enforcement – evidence that some shelters remain unfunded or little effective despite their physical existence 
In implementation, we filter residential buildings in low income regions, and slightly increase the height levels.

**Policy 6: Funding community-based networks in low-income areas (holistic approaches)**

Expected outcome: Social Vulnerability reduction - meeting diverse emergency needs
Concerns: Implementation/Enforcement – funds could not be available as soon as hazards hit, decreasing their effectivity. Not certain how groups would allocate funding. 
Implementation: filter non 
In implementation, we filter commercial buildings in low income regions, and slightly increase the height levels.

**Policy 7: Urban farming programs**

Expected outcome: Exposure Reduction - reserve of % of land to urban farming (by residents) in hazard-prone areas. Social Vulnerability reduction due to improved food security. 
Concerns: Equity – who would benefit from policy in practice and have access to produce

In implementating this policy, we change the occupancy type of 30% of the residulual buildings
into agriculture. So the damage curves for the agricultural areas is much lower than residental types.

**Policy 8: Emergency cash transfers to vulnerable households**

Expected outcome: Social Vulnerability reduction - strengthening of economic capacity. 
Concerns: Implementation/Enforcement – funds could not be available as soon as hazards hit, decreasing their effectivity. Equity – ‘invisible residents’ (e.g., migrants) would lose benefit. 
Implementation: damage curves of non-special buildings are suppressed.

**Policy 9: Waste collection and rivers cleaning program**

Expected outcome: Social Vulnerability reduction – reduced risk of diseases and other negative effects of waste mixed with water runoff
Concerns: Implementation/Enforcement – policy could take a long time to generate meaningful results. Not clear if effective in the immediate aftermath of a flood
Implementation: damage curves of every structure in the visioning scenarios are moderately suppressed.

**Policy 10: Enforcement of environmental protection zones**

Expected outcome: Reduced exposure in hazard-prone or environmentally sensitive areas
Concerns: Equity – increased land prices or displacement of informal settlers in environmentally sensitive areas
Implementation: some random subset of buildings are assigned as agriculture mimiching to create protected zones.

**Policy 11: DRR-oriented zoning and urban transformation (Istanbul)**

Change the exposure taxonomy strings to one higher step (for 50%)

**Policy 12: Increased monitoring and supervision on new constructions in terms of disaster-resilience (Istanbul)**

Change the exposure taxonomy strings to one higher step (for 50%)

**Policy 13: Taking social equality into consideration in the making of urbanisation and DRR policies (Istanbul)**

Increase impact threshold "one level" for impact 2,3,4,5 and 7 in low-income households

**Policy 14: Establishing financial supports to incentivise the public, which can be referred to as "policy financing" (Istanbul)**

Change the exposure taxonomy strings to one higher step (for 10%)

**Policy 15: Awareness raising on disasters and disaster risk reduction (Istanbul)**

Change the exposure taxonomy strings to one higher step (for 10%)

**Policy 16: Strengthening of Büyükçekmece bridge against earthquake and tsunami risks (IStanbul)**

Make the hospitals all HC

**Policy 17: Strengthening of public buildings (especially schools) against earthquake (Istanbul)**

All schools and hospitasl HC

**Policy 18: Increased financial assistance for people whose apartments are under urban transformation**

Change the exposure taxonomy strings to one higher step (for 50% of the buildings in low-income buildings)

**Policy 19: Increased monitoring and supervision of building stock**

Change the exposure taxonomy strings to one higher step (for 50%)

**Policy 20: Improvement of infrastructure**

Change the exposure taxonomy strings to one higher step (for 10%)