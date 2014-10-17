Welcome to the ShefAirQualityAgent wiki!

## Get observations for a specific sensor

    select ?s ?observationTime ?observationValue where {
      graph ?g {
        ?s <uri://opensheffield.org/properties#sensor>     <uri://opensheffield.org/datagrid/sensors/Groundhog1/LD-Groundhog1_NO2.ic> .
        ?s a <http://purl.oclc.org/NET/ssnx/ssn#ObservationValue> .
        ?s <http://purl.oclc.org/NET/ssnx/ssn#endTime> ?observationTime.
        ?s <http://purl.oclc.org/NET/ssnx/ssn#hasValue> ?observationValue
      }
    } LIMIT 1000

## List all sensors

    select ?sensor ?measures ?measuredesc where {
      ?sensor <http://purl.oclc.org/NET/ssnx/ssn#MeasurementProperty> ?measures .
      ?sensor a <http://purl.oclc.org/NET/ssnx/ssn#SensingDevice> .
      ?measures <http://purl.org/metadata/dublin_core#Title> ?measuredesc
    }



