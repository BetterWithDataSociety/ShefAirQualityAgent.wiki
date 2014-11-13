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



    select ?day, ?hour, avg(?observationValue),?0,?1 where {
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
