## Things you **must** change before running:

* sonde_predict.sh
  * **LAUNCH_LAT** - The latitude of the launch site you want to run predictions on
  * **LAUNCH_LONG** - The latitude of the launch site you want to run predictions on
* index.html
  * **map_centre_lat** - The latitude of a point where the map UI will center on. Set to a point somwehere between you and your launch site
  * **map_centre_long** - The latitude of a point where the map UI will center on. Set to a point somwehere between you and your launch site
------
## Things your *realy should* think about changing:

* sonde_predict.sh
  * **LAUNCH_SITE_STR** - String (usually the callsign) of the launch site. Used at the top header of the webpage. (Ex. KDVN for the NWS Quad Cities)
  * **LAUNCH_START_TIME** - Time at which launches start per day. *Must* be in UTC. Default is 00:000Z for NWS's 2x daily launches (00Z and 12Z).
  * **LAUNCH_STEP** - Time in hours between launches starting at LAUNCH_START_TIME. Default is 12 for NWS's 2x daily launches (00Z and 12Z).
  * **HOUR_RANGE** - The amount of time to run predictions for. Determines how many predictions are made and how much of the GFS model is downloaded in sonde_predict.py
* index.html
  * **home_lat** - Your home latitude
  * **home_long** - Your home longitude
  * **home_icon_enable** - Enable or disable the home location marker. set to `true` if you added your location 
------
## Things to note:

* sonde_predict.sh
  * **LATLON_DELTA** - Range in degrees that the prediction uses as a "fudge factor". Default is 10. *strongly* reccomended to leave alone!!
* index.html
  * **map_centre_zoom** - The level of zoom the map defaults to. 8 seems to be good to view most of your home state