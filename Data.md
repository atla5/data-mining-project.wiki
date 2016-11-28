## Data ##

### Introduction ###

|id |name|type|description|
|:--|:---|:---|:----------|
|01|beer|nominal|beer name|
|02|brewery|nominal|brewery name|
|03|location_state|nominal|state of origin (50)|
|04|location_region|nominal|region of origin (6)|
|05|stlye_12|nominal|mid-level, curated specification of beer styles (12)| 
|06|style_05|nominal|high-level, curated generic specification (50)|
|07|size|_nominal_|16 oz. or 12 oz. can (2)|
|08|ABV|rational|percentage alcohol by volume (2.7-12.8|
|09|IBU|rational|international bitterness unit (4-138)|

### Biases ###

The beer data is "skewed" in the sense that it only shows _craft_ beers brewed in _America_ 
  

### Data Cleaning ###

#### Beer Style ####

The initial data set had 100 styles, which needed to be trimmed down in order to simplify the 
  clustering of the data. With the intention of using agglomerative clustering and comparing
  the results to differing amounts of classifications, it became necessary to have multiple 
  attributes for the 'style' field.

After looking for various style guides online and at the complexity of the dataset (and its size), 
  as well as considering my existing craft beer knowledge, I decided to group the styles myself 
  (eliminating the beers whose style I was unsure about). 

Complications included:
- determining when/where the country of origin was relevant ([Belgian Dark Ale](), [Alt Bier](), 
  [English IPA](), etc.) 
- "dark" vs. "strong" ale
- "Ale Lager" distinction
- ...

#### Location ####

Some states or regions can become well known for a particular

The _city_ part of the 'location' field provided in the beer data - while interesting for other 
  reasons (creating an interactive map like craftcans or preparing a roadtrip beer tour) - was 
  not going to prove useful for the analysis and clustering. 

For this reason it was broken down into state (e.g. "NY", "ME", "TX") and by region, allowing the 
  algorithms a little leeway and something more to grab onto.
   