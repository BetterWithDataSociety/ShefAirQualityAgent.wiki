Simple copy of the AQ+ fast start guide (Google Doc) reproduced here for preservation.

What air quality datasets are available?
How is the data collected and how often is it updated?
Air pollutants measured
How do I get access to the data?
What air quality datasets are available?
The raw historical and current real time data are aggregated into a single searchable repository of AQ measurements. Both current and historic datasets use the same schema and can be queried interchangeably. Historical measurements from 8 separate stations (Groundhog 1-5, LD-Sheffield-Centre, LD_Tinsley and the Weather mast) reaching back to 2000 are available. 

# URLs in the AQ data.

AQ+ takes a semantic web approach to the publishing and querying of air quality data. URIs are the basic currency of the semantic web, and are used in AQ+ to uniquely identify everything from a sensing station to an individual measurement to the names of the pollutants being measured. Some examples

The sensor “Groundhog 1” has been seen to provide Nitrogen Oxide, PM10, Atmospheric pressure and Sulphur Dioxide readings. Groundhog 1 is represented by the following URI in the data:

uri://opensheffield.org/datagrid/sensors/Groundhog1

If you see this URL in the data, it refers to the Groundhog1 sensor.

Sensors are capable of measuring different things, when we want to talk about the NOx sensor at the groundhog1 station, we append the sensor onto the station URL, giving the following

uri://opensheffield.org/datagrid/sensors/Groundhog1/LD-Groundhog1_NO2.ic

By reading the URL, you can see we’re talking about Groundhog1s’ NO2 sensor

Access to the data is made through the query interface at http://apps.opendatasheffield.org/sparql 

The AQ+ Wiki has a number of example queries you can use to interrogate the data - see it here: https://github.com/BetterWithDataSociety/ShefAirQualityAgent/wiki/Sample-SPARQL

How is the data collected and how often is it updated?
Different stations have different reporting periods, but most are updated every 15-20 minutes. Sometimes there are periods of no measurements. We scrape the individual data from it’s original source and transform it into the Semantic Sensor Network ontology, then publish the data in this queryable form. We attempt to scrape in real time, so measurements should appear within the AQ+ database within 20 mins of being published by the sensor.
Air pollutants measured

Each station is capable of measuring a number of different pollutants, as explained in the following table. In line with the semantic approach taken, dbpedia concepts are used to label the measurement, so http://dbpedia.org/resource/Carbon_monoxide represents carbon monoxide, and can be used to find information about that pollutant.


sensor
measures
uri://opensheffield.org/datagrid/sensors/Weather_Mast/Weather_Mast.ic
http://dbpedia.org/resource/Outside_air_temperature
uri://opensheffield.org/datagrid/sensors/Sheffield_Tinsley/LD-Sheffield_Tinsley_NO2.ic
http://dbpedia.org/resource/NO2
uri://opensheffield.org/datagrid/sensors/Sheffield_Tinsley/LD-Sheffield_Tinsley_CO.ic
http://dbpedia.org/resource/Carbon_monoxide
uri://opensheffield.org/datagrid/sensors/Sheffield_Centre/LD-Sheffield_Centre_SO2_15min.ic
http://dbpedia.org/resource/Sulfur_dioxide
uri://opensheffield.org/datagrid/sensors/Sheffield_Centre/LD-Sheffield_Centre_PM25_Gravimetric.ic
http://dbpedia.org/resource/PM_2.5
uri://opensheffield.org/datagrid/sensors/Sheffield_Centre/LD-Sheffield_Centre_PM10_Gravimetric.ic
http://dbpedia.org/resource/PM_10
uri://opensheffield.org/datagrid/sensors/Sheffield_Centre/LD-Sheffield_Centre_O3.ic
http://dbpedia.org/resource/Ozone
uri://opensheffield.org/datagrid/sensors/Sheffield_Centre/LD-Sheffield_Centre_NO2.ic
http://dbpedia.org/resource/NO2
uri://opensheffield.org/datagrid/sensors/Sheffield_Centre/LD-Sheffield_Centre_CO.ic
http://dbpedia.org/resource/Carbon_monoxide
uri://opensheffield.org/datagrid/sensors/Groundhog5/LD-Groundhog5_PM10_Gravimetric.ic
http://dbpedia.org/resource/PM_10
uri://opensheffield.org/datagrid/sensors/Groundhog5/LD-Groundhog5_O3.ic
http://dbpedia.org/resource/Ozone
uri://opensheffield.org/datagrid/sensors/Groundhog5/LD-Groundhog5_NO2.ic
http://dbpedia.org/resource/NO2
uri://opensheffield.org/datagrid/sensors/Groundhog4/LD-Groundhog4_PM10_Gravimetric.ic
http://dbpedia.org/resource/PM_10
uri://opensheffield.org/datagrid/sensors/Groundhog4/LD-Groundhog4_O3.ic
http://dbpedia.org/resource/Ozone
uri://opensheffield.org/datagrid/sensors/Groundhog4/LD-Groundhog4_NO2.ic
http://dbpedia.org/resource/NO2
uri://opensheffield.org/datagrid/sensors/Groundhog3/LD-Groundhog3_SO2_15min.ic
http://dbpedia.org/resource/Sulfur_dioxide
uri://opensheffield.org/datagrid/sensors/Groundhog3/LD-Groundhog3_PM10_Gravimetric.ic
http://dbpedia.org/resource/PM_10
uri://opensheffield.org/datagrid/sensors/Groundhog3/LD-Groundhog3_NO2.ic
http://dbpedia.org/resource/NO2
uri://opensheffield.org/datagrid/sensors/Groundhog2/LD-Groundhog2_SO2_15min.ic
http://dbpedia.org/resource/Sulfur_dioxide
uri://opensheffield.org/datagrid/sensors/Groundhog2/LD-Groundhog2_PM2.5.ic
http://dbpedia.org/resource/PM_2.5
uri://opensheffield.org/datagrid/sensors/Groundhog2/LD-Groundhog2_PM10_Gravimetric.ic
http://dbpedia.org/resource/PM_10
uri://opensheffield.org/datagrid/sensors/Groundhog2/LD-Groundhog2_NO2.ic
http://dbpedia.org/resource/NO2
uri://opensheffield.org/datagrid/sensors/Groundhog1/LD-Groundhog1_SO2_15min.ic
http://dbpedia.org/resource/Sulfur_dioxide
uri://opensheffield.org/datagrid/sensors/Groundhog1/LD-Groundhog1_Pressure.ic
http://dbpedia.org/resource/Atmospheric_pressure
uri://opensheffield.org/datagrid/sensors/Groundhog1/LD-Groundhog1_PM10_Gravimetric.ic
http://dbpedia.org/resource/PM_10
uri://opensheffield.org/datagrid/sensors/Groundhog1/LD-Groundhog1_NO2.ic
http://dbpedia.org/resource/NO2




How do I get access to the data?
You can query the data directly :

Head over to http://apps.opendatasheffield.org/sparql and https://github.com/BetterWithDataSociety/ShefAirQualityAgent/wiki/Sample-SPARQL to select a sample query. For example, if you want to know what the most recent measurement for all sensors is, you might copy the following

    select ?sensor, ?measures, ?lat, ?long, ?timestamp, ?observationValue
    where {
        ?observation <http://purl.oclc.org/NET/ssnx/ssn#hasValue> ?observationValue .
        ?observation <http://purl.oclc.org/NET/ssnx/ssn#endTime> ?timestamp .
        ?observation <uri://opensheffield.org/properties#sensor> ?sensor .
        ?sensor <http://purl.oclc.org/NET/ssnx/ssn#MeasurementProperty> ?measures .
        ?sensor <http://www.w3.org/2003/01/geo/wgs84_pos#long> ?long .
        ?sensor <http://www.w3.org/2003/01/geo/wgs84_pos#lat> ?lat .
        {
            select (max(?r) AS ?observation)
            where {
                ?r a <http://purl.oclc.org/NET/ssnx/ssn#ObservationValue> .
                ?r <uri://opensheffield.org/properties#sensor> ?sensor .
            }
            GROUP BY ?sensor
        }
    }

This query is quite intensive and will take a few moments to return. It will, however, report on all sensors and all historic data. This query is therefore useful to see which sensors have ceased measurements [and when they last reported].

You can use the dropdown on the bottom of the query page to select different output formats, from HTML to csv/tsv and other representations.

To get actual measurements, you could use a query like this [Substituting the URI of the sensor you wish to collect data for]. This example is obtaining measurements for groundhog1 NO2 sensor between the 13 October and 13th November 2014.

    select max(?day), max(?hour), avg(?observationValue)
    where {
      graph ?g {
        ?s <uri://opensheffield.org/properties#sensor>         <uri://opensheffield.org/datagrid/sensors/Groundhog1/LD-Groundhog1_NO2.ic> .
        ?s a <http://purl.oclc.org/NET/ssnx/ssn#ObservationValue> .
        ?s <http://purl.oclc.org/NET/ssnx/ssn#endTime> ?observationTime.
        ?s <http://purl.oclc.org/NET/ssnx/ssn#hasValue> ?observationValue .
        BIND (bif:subseq( str( ?observationTime ),0,11) AS ?day) .
        BIND (bif:subseq( str( ?observationTime ),11,13) AS ?hour) .
        BIND (bif:subseq( str( ?observationTime ),0,13) AS ?dayhour) .
        FILTER ( xsd:date(?observationTime) > xsd:date("2014-10-13") && xsd:date(?observationTime) <=  xsd:date("2014-11-13") )  
      }
    }
    GROUP BY ?dayhour
    ORDER BY ?dayhour
    LIMIT 10000


Or download bulk data from data.sheffield.gov.uk using the following URL:
Still working on bulk export to socrata. Will be under http://data.sheffield.gov.uk

Anyone wanting a bulk export should ping me directly for now [Be a useful test case TBH]

