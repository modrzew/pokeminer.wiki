Key | Values | Description
--- | --- | ---
`DB_ENGINE` | `sqlite:///db.sqlite`<br>`mysql+mysqldb://user:pass@host/database` | Database engine. [Anything acceptable by SQLAlchemy](http://docs.sqlalchemy.org/en/latest/core/engines.html) is ac`epted here.
`AREA_NAME` | `u'Wrocław'` | Name of scanned area (e.g. city name) - required for reports.
`MAP_START` | `(12.3456, 14.5)` | Coordinates (lat, lon) of top left corner of the area.
`MAP_END` | `(13.4567, 15.321)` | Coordinates (lat, lon) of bottom right corner of the area.
`GRID` | `(4, 5)` | Workers configuration. Also indicates how many workers will be spawned.
`CYCLES_PER_WORKER` | `3` | How many times worker will scan its area before restarting (i.e. logging in again).
`LAT_GAIN` | `0.001` | Determines vertical spread of points.
`LON_GAIN` | `0.0015` | Determines horizontal spread of points.
`ACCOUNTS` | list of `('user', 'password', 'service')` | Service may be `ptc` or `google`. Each worker needs a separate entry here (even if credentials are the same).
`TRASH_IDS` | `[13, 16, 19, 21, 41, 96]` | Hide these Pokemon from live map.
`STAGE2` | `[3, 6, 9, 12, 15, 18]` | List of Pokemons used for "stage 2 & rare" section of the report.
`REPORT_SINCE` | `datetime(2016, 7, 29)` | Date from which reports should start. Set to `None` if you want to disable it.

# Lat & lon gain

1 degree of longitude is 110 km at the equator and goes to 0 km as you go to the north/south pole. There's no automatic mechanism for calculating that, so you need to adjust the spread of points for the workers, so that they 1) don't overlap too much, and 2) whole scan area is covered.

There's a button for visualizing scan area on the live map, you can use it to see whether whole scan area is covered.

See [issue #72](https://github.com/modrzew/pokeminer/issues/72) for discussion.