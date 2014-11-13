For a given sensor, group by hour, ready to plot measurements as 24 lines with day along bottom.

    select bif:subseq( str( ?observationTime ), 0, 13 ), bif:subseq( str( ?observationTime ), 0, 11 ), bif:subseq( str( ?observationTime ), 11, 13 ), avg(?observationValue) where {
      graph ?g {
        ?s <uri://opensheffield.org/properties#sensor>     <uri://opensheffield.org/datagrid/sensors/Groundhog1/LD-Groundhog1_NO2.ic> .
        ?s a <http://purl.oclc.org/NET/ssnx/ssn#ObservationValue> .
        ?s <http://purl.oclc.org/NET/ssnx/ssn#endTime> ?observationTime.
        ?s <http://purl.oclc.org/NET/ssnx/ssn#hasValue> ?observationValue
      }
    }
    GROUP BY (bif:subseq( str( ?observationTime ), 0, 13 ) )
    ORDER BY (bif:subseq( str( ?observationTime ), 0, 13 ) )
    LIMIT 100