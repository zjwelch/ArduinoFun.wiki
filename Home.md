This is a pet project to attempt to build a prototype for a modular and dynamic multi-zone HVAC system. Currently most available systems have several problems:

* They are extremely costly ($6-10K+)
* They are typically limited to low numbers of zones (1-3) and require duplicate systems to expand ($$$)
* They typically assume entire floors or large areas as zones even when those areas have multiple closed spaces
* They do not account for variables within those zones
* They typically do not regulate static pressures or environmental issues effectively
* They typically do not learn occupant behaviors
* They typically do not make pro-active or anticipatory decisions based on predicted weather
* They are almost entirely re-active
* They don't well integrate with more modern smart thermostats/devices like Nest/EcoBee/ZWave, etc.
* Additionally, the zone monitoring is typically 1-2 dimensional only recording temperature and humidity.

Modern HVAC design is quite complex and to be done "highly accurately" requires exhaustive calculations in Manual J and other proprietary mathematical solutions. However, discussing the most common solutions with industry professionals there are a good number of "short cuts" that achieve 85-95% effectiveness in system design and efficiency.

This system is based on the idea that applying basic "best practices" from a whole house system perspective will provide that 85-95% effective performance under typical operational situations. This system is also assuming "Forced Air" as the primary (or at least cooling) method implored. These best practices are baked into a small handful of general guidelines that are part of the core design mentality:

1. Each room should have a reasonably sized source duct for the separable (door) square footage.
2. Each room should have a reasonably sized return duct (or wall cavity) for the separable square footage.
3. The return should be at least 10-15% larger than the source.
4. Source ducts should be on an outside wall near the largest window(s).
5. Return ducts should be on an inside wall closest to the "heart" of the home - the most central point.
6. Sensors should be placed so that they are not directly above or adjacent to either source or return ducts.
7. Each source duct run ought to have an electronic damper installed that interfaces with this system.
8. There is a primary modern smart/learning thermostat installed that controls the forced air furnace/coil system.
*  Oddly shaped rooms or rooms with multiple exterior walls/windows may need additional registers and/or air 
   flow methods beyond the scope of this system.
** Boiler systems or supplemental steam heat systems may still work with this system, but performance and 
   effectiveness cannot be assumed and may vary wildly.

The intended logical system design will work something like this:

1. Zone Panel (ZP) reads environmental variables, feeds them to the Zone Controller Brain (ZCB)
2. ZCB stores the data points in a database, averages the data, checks for specific requests
3. ZCB analyzes new data along with current weather reports then executes any specific requests
4. ZCB determines best action (wait or turn on heat/cool/fan) and logs action data points
5. Electronic dampers may be adjusted according to analysis, then action is executed
6. ZP continues to read environment variables and feed the information so ZCB can validate its decisions
7. Over time ZCB will learn user behavioral patterns and in combination with annual weather data make predictive 
   decisions and self regulate based on archived user decisions and responses. (Stretch goal).
8. Eventually this system has potential to be integrated into a larger smart home eco system and incorporate data from 
   many various types of IoT devices with an endless potential (Stretch goal).

Development on the first prototype Zone Panel began earlier this year (March/April) and was part of a larger attempt to familiarize with the Adafruit/Arduino eco system. Now, sensors/micro-controllers have been selected and in conjunction with a long standing home renovation effort, the system will be largely beta tested in my own home as major portions of that restoration project are completed. Estimations for the first panel and system dry run are fall/winter of 2017 during the transition into heating season.

As an aside, one of the core design principals of the system as a whole is its non interruption of a standard HVAC system in case of failure. By integrating with my Nest via API only to induce demand that system can function normally without any ill effects of failures of this separate control method. Also, in line with this methodology, all electronic dampers will be designed to be "Normally Open" so that if there is a system failure all ducts will simply hold last position or return to a neutral open state.

