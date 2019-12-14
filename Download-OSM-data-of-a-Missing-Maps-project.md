# Current OSM data

## Prerequisites
Get the bounding box and the perimeter of the project do following the [README instructions](https://github.com/NicolasGrosjean/Missing_Maps_OSM_data_exporter/blob/master/README.md) with the help of the project id which can be found in the [HOT tasking manager](https://tasks.hotosm.org/contribute).

## Get OSM data

There is several ways to get the OSM data, so the following sub-section are exclusives.

### Quick OSM (QGIS plugin)

Open QGIS and load the perimeter (this json file is a vector layer as another).

If it has done before, install the Quick OSM plugin.
After installing this, a white magnifying glass on a green background will appear in the panels below the menus.

Open the plugin and put
* _building_ as key
* _Layer extend_ as type
* the perimeter layer as argument of the _layer extend_
Finally run the query

[IMAGE]

[IMAGE]

### [HOT Export Tool](https://export.hotosm.org)

**WARNING 1** : This solution can take a lot of time, it depends of the server loading. It can take hours !

**WARNING 2** : To use this tool you need an OSM account.

Connect to the HOT Export Tool with your OSM account.
It will ask after an e-mail address to say you when the export is completed.

Copy-paste the bounding box at the upper right of the page in the search bar.

[IMAGE]

At left of the page put a Name and a Project, then click on Next.

[IMAGE]

Choose the export format, shapefile for example.

[IMAGE]

Choose the tag to export (buildings, land use, natural and water for example).
The best thing is to load a configuration created by your team to standardize the data.

[IMAGE]

Read the summary and choose the options.
You can put nothing or just publish the export to let other people get information on the current server loading.

[IMAGE]

After creating the export, you are direct to export page.
You can copy-paste this URL to consult this export later, in all case you will receive an e-mail when it was completed.
[IMAGE]

# Historical OSM data
Coming in future versions, please be patient