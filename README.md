# Public Transit Dashboard

## URL
https://milaboj.github.io/publicTransitDashboard/index.html

Seattle Public Transit Accessibility Smart Dashboard:

For our project, we will be developing a Smart Dashboard. We would like to utilize the dataset of public services. More specifically, transit and Seattle City GIS. We want to create a map that informs bus stops and light rail stations in Seattle, origin to destination (OD), and measures how close neighborhoods are to transit. We think that a good city requires accessible, efficient, and reliable transit. We want to make sure that while developing our dashboard, we are critically thinking about the production and carefully designing visual stories, interpretation, and contextualizing societal influence on our product.

Smart Dashboard:

For our map projection, we will be using the Web Mercator projection (EPSG:4326), a universally accepted web map visualization. The map zoom mainly focused on the Greater Seattle area, with the ability to zoom in and out. This map is also the standard projection used in Mapbox and is well-suited for our project because it preserves the familiar spatial relationships that commuters and local policymakers would expect when navigating an urban environment like Seattle. By using proportional symbols, we hope to present a visual index of the advantages and disadvantages of the chosen OD.

Features and Functionality:

Key features of our Dash Dashboard will include layer toggling, zoom and pan navigation, and clickable pop-ups displaying information about each transit stop, like legends informing transportation quality. In addition, there will be buffer zones around stops that represent approximate walking distances to these stops. These buffer areas will allow users to visually compare which neighborhoods fall within convenient walking distance to transit. These functions should be achievable within the time constraint of the quarter using a web mapping platform like Mapbox.

Target Audience and Multimedia:

The target audience will be directed to commuters and possibly local politicians. With this in mind, our action is to address areas that do not have easily accessible public transportation. The map may be useful to residents interested in understanding how accessible public transportation is in their neighborhood and where improvements may be needed. We hope to have a dashboard that is not just for commuters but allows deeper insights into accessibility, highlighting neglected neighborhoods, and discussions on systematic changes.

Inspiration and Design Approach:

Our design is inspired by digital geography, “Create a Smart Dashboard” lab, and urban planning projects that use interactive mapping to communicate accessibility and equity issues. Ideas such as transit accessibility dashboards and urban mobility maps that allow users to explore spatial relationships. This can show how GIS can be used both for visualization and public engagement. 

Data Sources:

To develop our Smart Dashboard, we will use publicly available data sources from Seattle City GIS and GIS King County. These datasets include transit stop locations, route information, Seattle neighborhood boundaries, and basic demographic data from the census to help contextualize our analysis. This data source is used to highlight the highs and lows of commuting, giving our Seattleites commuters a way to plan transportation accordingly.

King County Bus network: 
https://gis-kingcounty.opendata.arcgis.com/datasets/4af32639372044f0b3256c8d0e0f40a7_0/explore 

Light Rail: 
 https://data-seattlecitygis.opendata.arcgis.com/datasets/light-rail-stations-1/about

Seattle Frequent Transit Service Area: 
https://data-seattlecitygis.opendata.arcgis.com/datasets/159745030bdc4276b0e9f1b20b23b46b_0/explore?location=47.619346%2C-122.326310%2C11 

Neighborhoods: 
https://data-seattlecitygis.opendata.arcgis.com/datasets/b4a142f592e94d39a3bf787f3c112c1d_0/explore?location=47.614610%2C-122.336918%2C11

Transit Routes:
https://gis-kingcounty.opendata.arcgis.com/datasets/ec3ec9492c0846e8a5e93d056a8cdc4f/explore?location=47.665832%2C-122.307712%2C15
