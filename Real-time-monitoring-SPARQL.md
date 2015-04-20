# All real time stations

Actually this is all sensing devices minus diffusionTubes, really we need to assert a type for realTime 

    select ?s where {
      ?s a <http://purl.oclc.org/NET/ssnx/ssn#SensingDevice>
      FILTER(NOT EXISTS { ?s a <uri://opensheffield.org/types#diffusionTube> } )
    }
