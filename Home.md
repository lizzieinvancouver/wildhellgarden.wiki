
***
Welcome to the wildhellgarden wiki!


In the fall of 2016, we started planting and preparing our beautiful Common Garden. We have been able to collect BBCH data on ~400 individuals from 2018-2020 starting at the end of February through mid November each year, recording observations twice a week. On top of all of that we have SLA and height measurements for 2018 and 2019. 

Our garden includes 18 species (below is the key): 

* ACEPEN = Acer pensylvanicum 
* ACESPI = Acer spicatum 
* ALNINC = Alnus incana 
* AMECAN = Amelanchier canadensis
* AROMEL = Aronia meloncarpa
* BETALL = Betula alleghaniensis 
* BETPAP = Betula papyrifera
* BETPOP = Betula populifolia
* DIELON = Diervilla lonicera
* MYRGAL = Myrica gale
* QUEALB = Quercus alba
* QUERUB = Quercus rubra
* SAMRAC = Sambucus racemosa
* SORAME = Sorbus americana
* SPIALB = Spirea alba
* SPITOM = Spirea tomentosa
* VACMYR = Vaccinium myrtelloides
* VIBCAS = Viburnum cassinoides

We collected seeds from four different sites:

* Harvard Forest (HF): 42.531705
* White Mountains (WM): 44.112337
* Second College Grant (GR): 44.794942
* Saint-Hippolyte (SH): 45.932675


# **Major Questions**
1) What was survivorship across species and populations? 
2) We are most interested in understanding the inter vs intra-specific variation among and within species across all major phenophases and across all interphenophase durations. (Are there provenance differences in phenology)?
3) How do early phenophase durations relate to later phenophases?
4) (Within-species focus here): What percentage (and absolute length) of the season do individuals devote to flowering and fruiting? Do individuals invested more in growth, invest less in reproduction? (As of May 2022, less interest in this).
5) What are the phenological differences in male and female flowers (only dieocious and monocieous species ... but many of our species are `perfect')
6) Traits 1: Step 1 here is look for provenance effect of traits. 
7) Traits 2: Individual-level effects within provenance.

What are our biological expectations?
* If there is a population level effect is latitudinal or just for range edges? 
* Do we see a stronger effect for budset than budburst (and other phases)? 
* If we see an effect of population for flowering, is it predicted by species-level traits in pollination and/or dispersal syndrome? 
* If we see differences in phenology, do we see differences in traits that make sense? So if you have a shorter growing season, you would high higher photosyn rate (aka: high SLA), and end up shorter? Alternatively, they could grow fast and thus be taller when you look at heights over the short period we looked at. 
* If we see an effect of year: can it be explained by the different years of climate that we had?

**Visualizations -- must do**
* Plot model-estimated date for each event for each species: x-axis is site (organized south to north) and the Y axis is data ... group by species and event.

Models for the above:
1) Visualize the data first! If you think you see anything, run an rstanarm model.... (logit nested model).  
2) Intercept only model that Cat already fit. See nointer_threelevelwpop_pheno_ncp.stan for example. Dan, Deirdre and Lizzie think you can interpret the model as follows:
```
a_sppop0 # population level offset from species
a_sp # species level effect
a_sppop # species level + population level added together
```
In Cat's code `pophere` is a unique identifier for population x species (population IDs do not repeat across species) -- so to get the conversion you do something like:
```
bbgetpopall <- subset(bb.stan, select=c("spp", "site", "pophere")
bbgetpop <- bbgetpopall[!duplicated(bbgetpopall), ]
```

3) Run the models Ailene ran for her pheno sequences paper but with individual-level (plant in the garden data) ... run one model for each year to start. After that you would make predictions across years. [This is a self-contained project as well as we can tell ... so would be great for someone to pick up and run with ... such as a new student in the lab or a very interested UG.]
4) Is a follow-up of Question 2. 
5) Would require some new data cleaning to grab male and female data that we did collect, but cleaned away currently. ... Would be good if we need to add data or a student wants to work on a project!
6) Traits 1: Run Cat's models with trait data. 
7) Traits 2: Step 1 on this would be to check how many individuals we actually have planted (before even attempting models). 

Manuscript thoughts ...
* Multi-species common garden of phenology (especially of many events) is cool and rare. We should publish a paper on this alone. Dan should work on it.
* Deirdre should analyse the traits for provenance effects, as these could be good data for her traits work (could bolster her paper on east-west phenology x traits)
* If all that happens then we could decide if we want to do both together (but maybe we're done by then, who knows)