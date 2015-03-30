# List all diffusion tubes

    select ?s 
    where {
      ?s a <uri://opensheffield.org/types#diffusionTube>
    }

    select ?s ?name ?lat ?lon
    where {
      ?s a <uri://opensheffield.org/types#diffusionTube> .
      ?s <http://www.w3.org/2000/01/rdf-schema#label> ?name .
      ?s <http://www.w3.org/2003/01/geo/wgs84_pos#lat> ?lat .
      ?s <http://www.w3.org/2003/01/geo/wgs84_pos#long> ?lon
    }

## All properties where the sensor is 91ECC801-0B2D-434B-A36D-FF224AC053C5

    select ?s ?p ?o 
    where {
    ?s <uri://opensheffield.org/properties#sensor>     <uri://opensheffield.org/datagrid/sensors/diffusionNetwork/91ECC801-0B2D-434B-A36D-FF224AC053C5> .
    ?s ?p ?o
    }
    order by ?s

## All measurements for a specific tube location

    select ?date ?value
    where {
      ?s <uri://opensheffield.org/properties#sensor> <uri://opensheffield.org/datagrid/sensors/diffusionNetwork/91ECC801-0B2D-434B-A36D-FF224AC053C5> .
      ?s <http://purl.oclc.org/NET/ssnx/ssn#endTime> ?date .
      ?s <http://purl.oclc.org/NET/ssnx/ssn#hasValue> ?value .
    }
    order by ?s

## All diffusion tube measurements in 2013 : name, loc and value

    select ?label ?lat ?lon ?value
    where {
      ?s a <uri://opensheffield.org/types#diffusionTube> .
      ?s <http://www.w3.org/2000/01/rdf-schema#label> ?label .
      ?s <http://www.w3.org/2003/01/geo/wgs84_pos#lat> ?lat .
      ?s <http://www.w3.org/2003/01/geo/wgs84_pos#long> ?lon .
      ?measurement <uri://opensheffield.org/properties#sensor> ?s .
      ?measurement <http://purl.oclc.org/NET/ssnx/ssn#hasValue> ?value .
      ?measurement <http://purl.oclc.org/NET/ssnx/ssn#endTime> "2013-12-31T23:59Z" .
    }
