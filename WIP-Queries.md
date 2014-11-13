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




    select ?day, avg(?observationValue),
       max(?0), max(?1), max(?2), max(?3), max(?4), max(?5), max(?6), max(?7), max(?8), max(?9), max(?10), max(?11), max(?12) where {
      graph ?g {
        ?s <uri://opensheffield.org/properties#sensor>     <uri://opensheffield.org/datagrid/sensors/Groundhog1/LD-Groundhog1_NO2.ic> .
        ?s a <http://purl.oclc.org/NET/ssnx/ssn#ObservationValue> .
        ?s <http://purl.oclc.org/NET/ssnx/ssn#endTime> ?observationTime.
        ?s <http://purl.oclc.org/NET/ssnx/ssn#hasValue> ?observationValue .
        BIND (bif:subseq( str( ?observationTime ),0,13) AS ?day) .
        BIND (bif:subseq( str( ?observationTime ),13,15) AS ?hour) .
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
        BIND (IF ( ?hour="11", ?observationValue , 0 ) AS ?12 ) .

      }
    }
    GROUP BY ?day
    ORDER BY ?day
    LIMIT 100


