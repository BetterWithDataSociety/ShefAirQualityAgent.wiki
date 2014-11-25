For a given sensor, group by hour, ready to plot measurements as 24 lines with day along bottom.

    select ?day, avg(?observationValue),max(?0),max(?1) where {
      graph ?g {
        ?s <uri://opensheffield.org/properties#sensor>     <uri://opensheffield.org/datagrid/sensors/Groundhog1/LD-Groundhog1_NO2.ic> .
        ?s a <http://purl.oclc.org/NET/ssnx/ssn#ObservationValue> .
        ?s <http://purl.oclc.org/NET/ssnx/ssn#endTime> ?observationTime.
        ?s <http://purl.oclc.org/NET/ssnx/ssn#hasValue> ?observationValue .
        BIND (bif:subseq( str( ?observationTime ),0,13) AS ?day) .
        BIND (bif:subseq( str( ?observationTime ),13,15) AS ?hour) .
        BIND (IF ( ?hour=0, ?observationValue , 0 ) AS ?0 ) .
        BIND (IF ( ?hour=1, ?observationValue , 0 ) AS ?1 ) .
      }
    }
    GROUP BY ?day
    ORDER BY ?day
    LIMIT 100



    select ?day, avg(?observationValue), min(?hour), 
       max(?0), max(?1), max(?2), max(?3), max(?4), max(?5), max(?6), max(?7), max(?8), max(?9), max(?10), max(?11), max(?12),
       max(?13), max(?14), max(?15), max(?16), max(?17), max(?18), max(?19), max(?20), max(?21), max(?22), max(?23), max(?24) where {
      graph ?g {
        ?s <uri://opensheffield.org/properties#sensor>     <uri://opensheffield.org/datagrid/sensors/Groundhog1/LD-Groundhog1_NO2.ic> .
        ?s a <http://purl.oclc.org/NET/ssnx/ssn#ObservationValue> .
        ?s <http://purl.oclc.org/NET/ssnx/ssn#endTime> ?observationTime.
        ?s <http://purl.oclc.org/NET/ssnx/ssn#hasValue> ?observationValue .
        BIND (bif:subseq( str( ?observationTime ),0,11) AS ?day) .
        BIND (bif:subseq( str( ?observationTime ),11,13) AS ?hour) .
        BIND (IF ( ?hour="00", ?observationValue , 0 ) AS ?0 ) .
        BIND (IF ( ?hour="01", ?observationValue , 0 ) AS ?1 ) .
        BIND (IF ( ?hour="02", ?observationValue , 0 ) AS ?2 ) .
        BIND (IF ( ?hour="03", ?observationValue , 0 ) AS ?3 ) .
        BIND (IF ( ?hour="04", ?observationValue , 0 ) AS ?4 ) .
        BIND (IF ( ?hour="05", ?observationValue , 0 ) AS ?5 ) .
        BIND (IF ( ?hour="06", ?observationValue , 0 ) AS ?6 ) .
        BIND (IF ( ?hour="07", ?observationValue , 0 ) AS ?7 ) .
        BIND (IF ( ?hour="08", ?observationValue , 0 ) AS ?8 ) .
        BIND (IF ( ?hour="09", ?observationValue , 0 ) AS ?9 ) .
        BIND (IF ( ?hour="10", ?observationValue , 0 ) AS ?10 ) .
        BIND (IF ( ?hour="11", ?observationValue , 0 ) AS ?11 ) .
        BIND (IF ( ?hour="12", ?observationValue , 0 ) AS ?12 ) .
        BIND (IF ( ?hour="13", ?observationValue , 0 ) AS ?13 ) .
        BIND (IF ( ?hour="14", ?observationValue , 0 ) AS ?14 ) .
        BIND (IF ( ?hour="15", ?observationValue , 0 ) AS ?15 ) .
        BIND (IF ( ?hour="16", ?observationValue , 0 ) AS ?16 ) .
        BIND (IF ( ?hour="17", ?observationValue , 0 ) AS ?17 ) .
        BIND (IF ( ?hour="18", ?observationValue , 0 ) AS ?18 ) .
        BIND (IF ( ?hour="19", ?observationValue , 0 ) AS ?19 ) .
        BIND (IF ( ?hour="20", ?observationValue , 0 ) AS ?20 ) .
        BIND (IF ( ?hour="21", ?observationValue , 0 ) AS ?21 ) .
        BIND (IF ( ?hour="22", ?observationValue , 0 ) AS ?22 ) .
        BIND (IF ( ?hour="23", ?observationValue , 0 ) AS ?23 ) .
        BIND (IF ( ?hour="24", ?observationValue , 0 ) AS ?24 ) .
      }
    }
    GROUP BY ?day
    ORDER BY ?day
    LIMIT 100

# XYZ - Date,Hour,Avg(Reading)  Observations between 2 dates suitable for gnuplot input

    select max(?day), max(?hour), avg(?observationValue)
    where {
      graph ?g {
        ?s <uri://opensheffield.org/properties#sensor>     <uri://opensheffield.org/datagrid/sensors/Groundhog1/LD-Groundhog1_NO2.ic> .
        ?s a <http://purl.oclc.org/NET/ssnx/ssn#ObservationValue> .
        ?s <http://purl.oclc.org/NET/ssnx/ssn#endTime> ?observationTime.
        ?s <http://purl.oclc.org/NET/ssnx/ssn#hasValue> ?observationValue .
        BIND (bif:subseq( str( ?observationTime ),0,11) AS ?day) .
        BIND (bif:subseq( str( ?observationTime ),11,13) AS ?hour) .
        BIND (bif:subseq( str( ?observationTime ),0,13) AS ?dayhour) .
        FILTER ( xsd:date(?observationTime) >= xsd:date("2014-10-13") &&
                 xsd:date(?observationTime) <= xsd:date("2014-11-13") )  
      }
    }
    GROUP BY ?dayhour
    ORDER BY ?dayhour
    LIMIT 100


## Annual averages PM2.5

    select ?sensor, ?year, avg(?observationValue), max(?observationValue), min(?observationValue)
    where {
      graph ?g {
        ?s <uri://opensheffield.org/properties#sensor> ?sensor .
        ?s a <http://purl.oclc.org/NET/ssnx/ssn#ObservationValue> .
        ?s <http://purl.oclc.org/NET/ssnx/ssn#endTime> ?observationTime.
        ?s <http://purl.oclc.org/NET/ssnx/ssn#hasValue> ?observationValue .
        ?sensor <http://purl.oclc.org/NET/ssnx/ssn#MeasurementProperty> <http://dbpedia.org/resource/Particulates> .
        BIND (bif:subseq( str( ?observationTime ),0,4) AS ?year) .
        FILTER ( ?observationValue > 0 )
      }
    }
    GROUP BY ?sensor ?year
    ORDER BY ?year ?sensor