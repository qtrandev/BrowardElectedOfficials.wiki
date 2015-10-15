# Broward Elected Officials CartoDB Tutorial

### Future wiki updates are at https://github.com/CodeForFtL/BrowardElectedOfficials/wiki

![Broward cities](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/broward_cities.png)

## Contents
##### [1. Creating a CartoDB account](#1-creating-a-cartodb-account-1)
##### [2. Downloading the data](#2-downloading-the-data-1)
##### [3. Creating a new CartoDB map](#3-creating-a-new-cartodb-map-1)
##### [4. Uploading the data](#4-uploading-the-data-1)
##### [5. Viewing the map](#5-viewing-the-map-1)
##### [6. Use default visualizations](#6-use-default-visualizations-1)
##### [7. Changing the styles](#7-changing-the-styles-1)
##### [8. Adding hover popup](#8-adding-hover-popup-1)
##### [9. Adding click popup](#9-adding-click-popup-1)
##### [10. Finishing up](#10-finishing-up-1)

## Steps

### 1. Creating a CartoDB account
* Go to https://cartodb.com
* Find and click the "Sign Up" button
![CartoDB Sign Up](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/cartodb_signup.png)
* The easiest option is to sign up with your Google account
* Once you have signed in, you will see the dashboard without any created maps
![CartoDB dashboard](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/cartodb_signed_in.png)

### 2. Downloading the data
* Go to http://gis.broward.org/GISData.htm
* Click on the "City Boundaries" link to download the zip file
![Broward GIS](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/broward_gis.png)
* Alternatively, the zip file can be downloaded directly at http://gis.broward.org/GISData/Zipfiles/cities.zip or from [here](../blob/master/wiki/cities.zip).
* The zip file contains [shapefiles](https://en.wikipedia.org/wiki/Shapefile) for the city boundaries. It doesn't have to be unzipped, but the contents in it are: ![Cities shapefiles contents](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/cities_zip_contents.png)

### 3. Creating a new CartoDB map
* On the CartoDB dashboard, click "New Map"
![CartoDB dashboard new map](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/dashboard_new_map.png)
* Choose to "Connect dataset", then ensure "Data file" is selected, then click "Browse"
![New map choose dataset](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/new_map_dataset.png)

### 4. Uploading the data
* Select the zip file downloaded earlier
![File chooser zip file](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/file_chooser.png)
* Click "Connect Dataset" to upload the zip file. It is optional to "Let CartoDB automatically guess the data type and content".
![Connect dataset](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/connect_dataset.png)
* Wait a minute for the dataset to be uploaded. Once finished the dashboard will show the created map
![Uploaded dataset](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/uploaded_dataset.png)

### 5. Viewing the map
* Click on the map to view it. An initial map is shown.
![Initial map](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/initial_map.png)
* Click on the "Data View" tab to see the raw data of each city
![Data view](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/data_view.png)

### 6. Use default visualizations
* Go back to the "Map View" and click the "wizards" menu
![Map view wizards](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/map_view_wizards.png)
* Select "Category" from the options and "cityname" as the "Column"
![Category wizard](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/wizards_category.png)
* Click on an empty area to hide the wizards menu then click to zoom out the map to show Broward county
![Zoom out](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/zoom_out_category_map.png)

### 7. Changing the styles
* Click on the "CSS" icon to open the CartoCSS editor. As we can see, default styles have been created by the Category wizard based on the "cityname".
![CartoCSS editor](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/cartocss_editor.png)
* Replace the content with your own styles. For example, use the following styles. Note that '#cities9999' could be replaced by the actual dataset name if that is not the default 'cities' name.
```css
/** category visualization */

#cities {
   polygon-opacity: 0.7;
   line-color: #FFF;
   line-width: 0.5;
   line-opacity: 1;
}

#cities[cityname="COUNTY REGIONAL FACILITY"] {
   polygon-fill: #DDDDDD;
}
#cities[cityname="FORT LAUDERDALE"] {
   polygon-fill: #b30000;
}
#cities[cityname="CORAL SPRINGS"] {
   polygon-fill: #084081;
}
#cities[cityname="PLANTATION"] {
   polygon-fill: #0868ac;
}
#cities[cityname="SUNRISE"] {
   polygon-fill: #2b8cbe;
}
#cities[cityname="WESTON"] {
   polygon-fill: #a8ddb5;
}
#cities[cityname="DANIA BEACH"] {
   polygon-fill: #1F78B4;
}
#cities[cityname="DAVIE"] {
   polygon-fill: #B2DF8A;
}
#cities[cityname="HOLLYWOOD"] {
   polygon-fill: #33A02C;
}
#cities[cityname="NORTH LAUDERDALE"] {
   polygon-fill: #FB9A99;
}
#cities[cityname="POMPANO BEACH"] {
   polygon-fill: #4eb3d3;
}
#cities[cityname="COCONUT CREEK"] {
   polygon-fill: #d7301f;
}
#cities[cityname="DEERFIELD BEACH"] {
   polygon-fill: #00441b;
}
#cities[cityname="TAMARAC"] {
   polygon-fill: #cc4c02;
}
#cities[cityname="MARGATE"] {
   polygon-fill: #cb181d;
}
#cities[cityname="PARKLAND"] {
   polygon-fill: #E31A1C;
}
#cities[cityname="OAKLAND PARK"] {
   polygon-fill: #addd8e;
}
#cities[cityname="LAUDERHILL"] {
   polygon-fill: #ffffcc;
}
#cities[cityname="PEMBROKE PINES"] {
   polygon-fill: #FDBF6F;
}
#cities[cityname="SOUTHWEST RANCHES"] {
   polygon-fill: #FF7F00;
}
#cities[cityname="TRIBAL LAND"] {
   polygon-fill: #CAB2D6;
}
#cities[cityname="UNINCORPORATED"] {
   polygon-fill: #6A3D9A;
}
#cities {
   polygon-fill: #5CA2D1;
}
```
* Click "Apply style" and see the map change colors based on the styles

### 8. Adding hover popup
* Click the popup icon to open the infowindow menu, then click the "Hover" tab
![infowindow menu](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/infowindow_hover.png)
* In the hover tab, click the cityname toggle button  
![infowindow hover cityname](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/infowindow_hover_cityname.png)
* Hover your mouse over any city on the map. The city name will display when you hover. You can enable any other column to display.
![Hover mouse over map](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/map_mouse_hover.png)

### 9. Adding click popup
* Click the popup icon and then the "Click" tab. Select the cityname and acreage toggle buttons. Drag the cityname item above acreage to determine the order those items are displayed in the popup.
![infowindow click popup](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/infowindow_click_drag.png)
* Click on any city on the map. A popup appears with the city name and the acreage.
![Click map to display popup](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/map_click_popup.png)

### 10. Finishing up

* Let others view your map by clicking "Publish" at the top right of the screen. Choose to share a link or embedding it on a website.
![Publish map](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/publish_map.png)
* You can also choose to export the map by clicking "Edit" then "Export layer"  
![Export layer](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/export_layer.png)
* The map data can be exported to many other formats such as CSV and GeoJSON  
![Export layer options](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/export_layer_options.png)

## Other Topics

### Displaying map on a website
* Click "Publish" at the top right of the screen. Copy the link ending with viz.json.  
![Publish viz json link](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/publish_viz_json.png)
* Create a simple web page such as creating an index.html file in your GitHub repo then creating a 'gh-pages' branch. In the index.html file of the 'gh-pages' branch or your own web page, you should have the following content:  
```html
<html>
<head>
  <title>Broward Elected Officials</title>
  <link rel="stylesheet" href="http://libs.cartocdn.com/cartodb.js/v3/themes/css/cartodb.css" />
  <script src="http://libs.cartocdn.com/cartodb.js/v3/cartodb.js"></script>
  <style>
    html, body, #map {width:100%; height:100%; padding: 0; margin: 0;}
  </style>
</head>
<body>
  <div id='map'></div>
  <script>
    cartodb.createVis('map', 'https://codeforftl.cartodb.com/api/v2/viz/4b423d54-658a-11e5-9994-0ec6f7c8b2b9/viz.json');
  </script>
</body>
</html>
```
* Replace the '...viz.json' link above with your copied link. Open the web page in a browser and you'll see the map.
* For an example, look at https://codeforftl.org/BrowardElectedOfficials and view the source code.

### Merging cities table with elected officials dataset
1. View all your datasets by clicking the top "Map" menu and selecting "Your datasets"  
![View datasets](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/view_datasets.png)
1. Import the "Elected Officials" dataset by clicking "New Dataset" then pasting in the URL for the dataset such as https://github.com/qtrandev/BrowardElectedOfficials/master/ElectedOfficials.txt  
![New dataset from URL](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/new_dataset_from_url.png)  
1. Click "Submit" then "Connect Dataset" to import. The "electedofficials" dataset now appears.
1. Click the original "cities" dataset you have been working with to begin the merge process  
![View imported dataset](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/view_datasets_imported.png)
1. Click the "Edit" menu at the top right of the screen, then click "Merge with dataset..."  
![Merge dataset](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/merge_datasets.png)
1. Choose "Column join" since both datasets have matching "cityname" columns  
![Merge column join](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/merge_column_join.png)
1. Select to merge with the "electedofficials" dataset. Select "cityname" columns from both datasets and click "Next Step"  
![Merge with cityname columns](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/merge_column_cityname.png)
1. Uncheck the "cityname" column on the "electedofficials" dataset since we don't want to duplicate the column in the merged dataset. Click "Merge Datasets" to merge.  
![Merge datasets](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/merge_datasets_final.png)
1. A new dataset is created. You'll have to start all over to create a new map by clicking "Visualize". Choose to create a new map when prompted.  
![Dataset created](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/merge_dataset_created.png)
1. You can style the new map like before. Note that the dataset has a new name so any CSS style code should use that name.  
![New map styling](https://github.com/CodeForFtL/BrowardElectedOfficials/blob/master/wiki/merge_dataset_new_map_styling.png)

### Possible future topics:
* Using custom CSS to embed images in popups
* Creating custom points and polygons on a map
* Advanced embed of the map on web pages using CartoDB.js