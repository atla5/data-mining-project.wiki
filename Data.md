### Introduction ###

|id |attribute|type|range|description|
|:--|:---|:---|:----|:----------|
|01|beer|nominal|1000|beer name|
|02|brewery|nominal|551|brewery name|
|03|location_state|nominal|50|state of origin|
|04|location_region|nominal|6|region of origin|
|05|stlye_12|nominal|12|mid-level, curated specification of beer styles| 
|06|style_05|nominal| 5| high-level, curated generic specification|
|07|size|_nominal_|2|16 oz. or 12 oz. can|
|08|ABV|rational|2.7-12.8| percentage alcohol by volume|
|09|IBU|rational|4-138|international bitterness unit|
|10|style_100|nominal|100|raw style value|

### Biases ###

The beer data is "skewed" in the sense that it only shows _craft_ beers brewed in _America_.

### Data Cleaning ###

The most time intensive part of the project, data cleaning brought the size of the data set down
  from the initial 2304 entries down to ___. Rudimentary cleaning was done to remove entries without
  IBU or ABV values. 

#### Beer Style ####

The initial data set had 100 styles, which needed to be trimmed down in order to simplify the 
  clustering of the data. With the intention of using agglomerative clustering and comparing
  the results to differing amounts of classifications, it became necessary to have multiple 
  attributes for the 'style' field.

After looking for various style guides online [ 
  [BJCP Style Comparison](http://www.bjcp.org/cep/BeerStyleComparison.pdf), 
  [BJCP Style Guide 2015](https://github.com/atla5/data-mining-project/blob/master/res/BJCP-2015-Beer-Cider-Mead-StyleChart.xlsx), 
  [Beer Advocate](https://www.beeradvocate.com/beer/style/),
  [Craftbeer.com](https://www.craftbeer.com/beer/beer-styles-guide),
  [3, 4] and at the complexity of the dataset (and its size), 
  as well as considering my existing craft beer knowledge, I decided to group the styles myself 
  (eliminating the beers whose style I was unsure about). 

Complications included:
- determining when/where the country of origin was relevant ([Belgian Dark Ale](), [Alt Bier](), 
  [English IPA](), etc.) 
- "dark" vs. "strong" ale
- "Ale Lager" distinction
- ...

#### Location ####

Some states or regions can become well known for a particular style of beer (e.g. Michigan and it's 
  Stouts [Craft Beer Anonymous [ep 161](http://www.craftbeeranonymous.com/?p=161), or a particular 
  take on a single style (e.g. East vs West Coast IPAs 
  [Craft Beer Anonymous [ep 135](http://www.craftbeeranonymous.com/?p=135)). This makes 'location' 
  a possibly important factor in beer clustering.

The _city_ part of the 'location' field provided in the beer data - while interesting for other 
  reasons (creating an interactive map like craftcans or preparing a roadtrip beer tour) - was 
  not going to prove useful for the analysis and clustering. 

For this reason it was broken down into state (e.g. "NY", "ME", "TX") and by region, allowing the 
  algorithms a little leeway and something more to grab onto.

- https://www.brewersassociation.org/statistics/by-state/
- 