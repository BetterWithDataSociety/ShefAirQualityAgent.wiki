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