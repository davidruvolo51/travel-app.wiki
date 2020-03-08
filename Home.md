# shinyTravel

Welcome to the travel-app wiki! Here you can learn more about the `shinyTravel` app.

## Contents

- [About](#about)
- [Methodology](#methodology)
    - [Data](#methodology-data)
    - [User Preferences Function](#methodology-userprefs)
    - [Development](#methodology-development)
- [Conclusions](#conclusions)
    - [Limitations](#conclusion-limitations)

<span id="about" />

## About

I am originally from the USA and I have moved around a lot over the last few years. At the moment, I'm based in Europe and I like to travel as much as possible. Whenever I visit a new city, I would like to visit museums, check out local coffee roasters, and enjoy local craft beer. I also like to make detailed travel itineraries so I can see as much as possible. However, I found it very tedious to spend hours researching places and reading travel blogs. I wanted something where I can look at everything in a single place. Like any other data scientists or web developer would do, I decided create my own app.

The `shinyTravel` app is a data-driven application that provides European travel destinations based on your preference for specialty coffee, breweries, and museums. Based on how important it is for you to visit each place on holiday, you will receive three recommended cities to visit. You can also limit the search field to one or more countries and even remove the more popular cities. After receiving the recommendations, you can view all locations in an interactive map or find other cities in tabular form. This application demonstrates how to design and develop a custom shiny app, as well as how to integrate commonly used frontend tools to make the development process easier. 

<span id="methodology" />

## Methodology

<span id="methodology-data" />

### Data

I developed this app based on my travel preferences. I am big fan of [specialty coffee](https://sca.coffee/research/what-is-specialty-coffee) and I use the fantastic [European Coffee Trip](https://europeancoffeetrip.com) (ECT) guides to make sure there are plenty of cafes to visit when I'm in a new European city. I used the [city guides](https://europeancoffeetrip.com/city-guides/) as the starting point as it is guaranteed that these cities have a specialty coffee scene. Data was sourced using the `rvest`, `magrittr`, `stringr` packages in a series of steps.

To generate a list of cafes by country and city, I took a [top down approach](https://github.com/davidruvolo51/travel-app-data/blob/master/scripts/data_1a_source_coffee.R) where I extracted a list of cities by country. Then I used the list of cities to create a list of cafes. Once I had the cafes, I was able to source cafe-level information (i.e., address, name, coordinates, etc.). Additional [queries](https://github.com/davidruvolo51/travel-app-data/blob/master/scripts/data_1b_geocode_cafes.R) were sent to Google Places API to collect more information about each place and to fill in missing data where possible. To run queries for other places, a dataset containing unique cities [was created](https://github.com/davidruvolo51/travel-app-data/blob/master/scripts/data_1c_build_cities.R). All cities were were geocoded to find the centroid of each city that could be used for running Overpass queries. 

Centroid was calculated by generating a bounding box for each city using the `getbb` function from the `osmdata` package and then finding the mean of the min and max values of latitude and longitude.

```r
brew$bb_centroid <- function(x) {
    d <- as.data.frame(x)
    return(
        data.frame(
            lng = (d$min[1] + d$max[1]) / 2,
            lat = (d$min[2] + d$max[2]) / 2,
            stringsAsFactors = FALSE
        )
    )
}
```

**Reference**: this function can be found in the following [script](https://github.com/davidruvolo51/travel-app-data/blob/master/scripts/utils/utils_1_brewery.R#L26).


Next, I wrote Overpass Queries for sourcing a list of breweries and museums in these cities. A 35000 meter search radius was used to limit the results around each city. OSM tags selected using [tagfinder.herokuapp.com](http://tagfinder.herokuapp.com) site and queries were wrapped into a function that could be used in a loop. The functions for finding breweries and museums are defined below. Queries were structured to return nodes, ways, and relations.

```r
# overpass api query for finding breweries
brew$overpass$new_query <- function(radius = 35000, lat, lng, timeout = 750) {
    paste0(
        "[out:json][timeout:", timeout, "];",
        "(",
        "nwr",
        "['craft'='brewery']",
        "(around:", radius, ",", lat, ",", lng, ");",
        "nwr",
        "['amenity'='restaurant']",
        "['microbrewery'='yes']",
        "(around:", radius, ",", lat, ",", lng, ");",
        "nwr",
        "['amenity'='pub']",
        "['microbrewery'='yes']",
        "(around:", radius, ",", lat, ",", lng, ");",
        "nwr",
        "['amenity'='bar']",
        "['microbrewery'='yes']",
        "(around:", radius, ",", lat, ",", lng, ");",
        "nwr",
        "['building'='brewery']",
        "(around:", radius, ",", lat, ",", lng, ");",
        ");",
        "out;",
        ">;",
        "out skel qt;",
        sep = ""
    )
}

# overpass api query for finding museums
museums$new_query <- function(radius = 35000, lat, lng, timeout = 750) {
    paste0(
       "[out:json][timeout:", timeout, "];",
        "(",
        "nwr['tourism'='museum']", "(around:", radius, ",", lat, ",", lng, ");",
        "nwr['museum'='history']", "(around:", radius, ",", lat, ",", lng, ");",
        "nwr['museum'='art']", "(around:", radius, ",", lat, ",", lng, ");",
        "nwr['museum'='railway']", "(around:", radius, ",", lat, ",", lng, ");",
        "nwr['museum'='local']", "(around:", radius, ",", lat, ",", lng, ");",
        "nwr['museum'='open_air']", "(around:", radius, ",", lat, ",", lng, ");",
        "nwr['museum'='technology']", "(around:", radius, ",", lat, ",", lng, ");",
        "nwr['museum'='nature']", "(around:", radius, ",", lat, ",", lng, ");",
        "nwr['museum'='military']", "(around:", radius, ",", lat, ",", lng, ");",
        "nwr['museum'='archaeological']", "(around:", radius, ",", lat, ",", lng, ");",
        "nwr['museum'='local']", "(around:", radius, ",", lat, ",", lng, ");",
        "nwr['museum'='transport']", "(around:", radius, ",", lat, ",", lng, ");",
        "nwr['museum'='living_history']", "(around:", radius, ",", lat, ",", lng, ");",
        "nwr['museum'='children']", "(around:", radius, ",", lat, ",", lng, ");",
        ");",
        "out;",
        ">;",
        "out skel qt;",
        sep = ""
    )
}
```

Scripts for sourcing [breweries](https://github.com/davidruvolo51/travel-app-data/blob/master/scripts/data_2a_source_breweries.R) and [museums](https://github.com/davidruvolo51/travel-app-data/blob/master/scripts/data_3a_source_museums.R) in each city were written and run in RStudio cloud. API requests were sent using the `httr` package and evaluated based on response. Results were saved to json format and merged in later scripts. Post-merge and semi-cleaned, additional Nominatim api queries were run to find fill in missing data were possible (i.e., geocoordinates, address, names, etc.). The process for sourcing breweries and museums took several days to run.

After all queries were run, the datasets were semi-cleaned and transformed. All column names were standardized to make joining easier. These datasets were sourced into the the main repo and prepared for integration into the app. All duplicated rows and cases with no place names were removed from the dataset. Incorrect coordinates were fixed case-by-case when locations appeared in places other than Europe. The data was reduced to columns of interest and then merged. 

The merged dataset was used to generate a list object that contains summaries of the dataset including the number of places by city, which was used to create the user preferences reference dataset and the geojson file for use in the interactive map. In the end, seven datasets were created. These are listed in the following table.

| name | used in prod | description
| :--- | :----: | :--- 
| `all_european_breweries.RDS` | no | the cleaned dataset containing all of the breweries by city
| `all_european_coffee.RDS` | no | the cleaned dataset containing all of the specialty coffee cafes by city
| `all_european_museums.RDS` | no | the cleaned dataset containing all museums by city
| `all_european_places.RDS` | no | a master list of the breweries, cafes, and museums
| `travel_summary_userprefs.RDS` | yes | a summary of all place types by city for use in the user preferences function
| `travel_summary_general.RDS` | yes | a summary of all places for use in the visualisations
| `travel_all_cities_geocoded.RDS` | no | all cities gecoded used to source all breweries and museums
| `travel.geojson` | yes | a list of all places by city in geojson format

<span id="methodology-userprefs" />

### User Preferences Function

The user preferences function, `travel_preferences`, was written for use in the application. Using the `travel_summary_userprefs` dataset, a weighted mean is calculated based on how important the user rates each place type. Where importance is how essential visiting a brewery, museum, or cafe is when traveling. The scale is defined as "Not at all" through "Essential". The scale and corresponding weights are defined in the following table.

| Scale | Weight | Interpretation
| :-- | :---: | :---
| Not At All | -5 | this place type is not important at all, avoid at all costs, never go
| Tend to avoid | -2 | these places are avoided; rarely or seldom go
| No Preference | 0.1 | the place neither important nor unimportant
| Tend to visit | 2 | Sometimes visit; tend to visit, but not a major item on the itinerary
| Essential | 5 | this place is important to a trip; tend to seek out; plan days around visiting these places

\*Note: a score of `0.1` was assigned to the rating `no preference` to make sure the results were properly returned. Otherwise, cities would be returned in alphabetical order.

The function itself consists of three steps.

1. Generate a new object that will be used to write the user preferences into (i.e., weighted means)
2. Create a new reference object based on user defined filters (i.e., countries, remove top cities, etc.)
3. Calculate weighted means where the weights are the user's preference for cafes, breweries, and museums.

Here is the function. This function can be found in the following [script](https://github.com/davidruvolo51/travel-app/blob/master/server/utils/travel_finder.R).

```r
travel_preferences <- function(weights, data) {

    #' Define a function that builds a blank user preferences object
    new_prefs <- function(data) {
        data.frame(
            id = data$id,
            city = data$city,
            country = data$country,
            lat = data$lat,
            lng = data$lng,
            data[, c("brewery", "cafe", "museum")] * 0,
            score = 0,
            stringsAsFactors = FALSE
        )
    }

    #' Create Required Objects (weights, references, and preferences)
    user_weights <- as.numeric(weights)
    refs <- as.matrix(data[, c("brewery", "cafe", "museum")])
    prefs <- new_prefs(data = data)

    #' Build a new score per city (weighted mean). I'm using my own
    #' weighted means formula in case I want to use the subscores in
    #' the app
    for (d in seq_len(NROW(refs))) {
        scores <- (refs[d, ] * user_weights)
        prefs[d, c("brewery", "cafe", "museum", "score")] <- cbind(
            rbind(scores),
            score = sum(scores) / sum(user_weights)
        )
    }

    #' Return
    return(prefs[order(prefs$score, decreasing = TRUE), ])
}
```

The values for the input arguments are defined in the server-side [search](https://github.com/davidruvolo51/travel-app/blob/master/server/pages/search.R) script.

<span id="methodology-development" />

### Development

After the all of the data was cleaned and the user preferences function was written, I started on the development of the app. My aims of the application were to demonstrate how to create a custom shiny app and integrate non-R/non-shiny tools into the development process. I also wanted the app to be optimized for all browsers and devices.

The project directory is structured in the following way.

```
+ travel-app/
    - data / 
    - server /
    - src / 
    - www /
    - ui.R
    - server.R
    - global.R
    ...
```

All of the datasets listed in the data section are located in the `data/` folder.

All server side code is located in the `server/` folder. Most importantly, all server side code is broken up into several smaller files. Each file corresponds to a specific page in the app. The server folder also contains code for all custom javascript handlers, application routing, and the user preferences function. 

The `src/` folder contains all of the pages in the app and functional components. Functional components include checkbox and radio input groups, as well as accordion components and other elements. The src folder also includes all `scss` files and fonts. All styles are transpiled and minified using the `yarn sass` and `yarn sass_build` scripts, and then written into the `www/css/` folder.

In the `www` folder, you can find all of the css and javascript assets, as well the svg illustrations used in the app. All illustrations were designed in sketch and exported to svg format. 

The initial development process took a few weeks followed by a few days of debugging and optimizations. There were a number of tools used to build the application, these are listed below.

Category | Name | Purpose
| :--- | :--- | :------
| ide | vscode | primary IDE for R, CSS, JavaScript; for R, I used python's radian with the RLanguageServer and R LSP Client extensions.
| dev | parcel.js | application bundler for integrating frontend tools in shiny application development process
| dev | sass | post-css module for writing better css; output file is `www/css/styles.min.css`
| dev | autoprefixer | a plugin for adding vendor prefixes to css
| dev | cssnano | a plugin for optimizing and minifying css files
| dev | babel.js | a dev tool for optimizing and minifying javascript code; output file is `www/js/index.min.js`
| viz | d3 | javascript modules for creating web-based visualizations (using `d3v5`)
| viz | topojson | javascript modules for processing geodata for d3-based maps
| viz | eu.topojson | data containing all EU country boundaries ([source](https://gist.githubusercontent.com/milafrerichs/69035da4707ea51886eb/raw/4cb1783c2904f52cbb8a258ee96031f9054d155b/eu.topojson))
| viz | mapbox | a WebGL API for developing vectorized maps using JavaScript


<span id="conclusions" />

## Conclusions

I enjoyed building the `shinyTravel` application. I find the custom route much better than using pre-built frameworks as I would rather than overriding styles or hacking code to get something to fit a specific purpose. I develop a projects using shiny and other UI frameworks such as React. I like the component approach to designing and developing UIs and in my shiny-based work, I try to integrate some of those concepts and tools during the development process. 

For those who wish to create a custom build. I would recommend the following.

1. **Plan the development process.** I strongly recommend developing a blueprint for your project. This may involve creating UI mockups (using Figma, Sketch, etc.), creating sample components, experimenting with other tools and builds, and getting feedback from others on your idea. GitHub projects provides a good method for tracking issues and ideas. Other project management tools are available. I would recommend using these tools to stay focused on the project.
2. **When developing the UI, develop based on behaviors not design**: Have a good idea of how the end user will interact with page and work backwards. For example, if you are creating an interactive visualization with multiple filters. Start with developing the input elements and the visualization, and then design once everything is working.
3. **Don't be afraid to abandon an idea**: Some ideas sound really great, but not all of them will work out. This may because there isn't enough data or a specific idea may require a tool(s) that are too complex to integrate. Whatever the reason, don't be afraid to abandon an idea.

<span id="conclusions-limitations" />

### Limitations

There are a few limitations to this application in terms of design and use. 

First, all of the data is based on cities where there are cafes with specialty coffee. This is no way a comprehensive dataset of all European destinations. 

Sourcing data for breweries and museums proved to be more challenging that I originally thought. 

Integrating more tools can lead to more issues.

Thank you for taking an interest in the `shinyTravel` app. If you have any questions or suggestions, feel free to open a new issue.
