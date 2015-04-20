# Find all current permits

    select ?s
    where { 
      ?s a <uri://opensheffield.org/types#industrialPermit>
    }


# All props of all permits

    select ?s ?p ?o
    where { 
      ?s a <uri://opensheffield.org/types#industrialPermit> .
      ?s ?p ?o .
    }
    order by ?s

# All props of petrol stations

select ?s ?p ?o
where { 
  ?s a <uri://opensheffield.org/types#industrialPermit> .
  ?s <uri://opensheffield.org/properties#permitType> "petrol-station" .
  ?s ?p ?o
}
order by ?s

# QUery used by open data kiosk

    select ?lat ?lon ?label ?addrLabel ?docUrl ?type ?section
    where { 
      ?s a <uri://opensheffield.org/types#industrialPermit> .
      ?s <http://www.w3.org/2003/01/geo/wgs84_pos#lat> ?lat .
      ?s <http://www.w3.org/2003/01/geo/wgs84_pos#long> ?lon .
      ?s <http://www.w3.org/2000/01/rdf-schema#label> ?label .
      ?s <uri://opensheffield.org/properties#permitAddressLabel> ?addrLabel .
      ?s <uri://opensheffield.org/properties#permitDocumentURI> ?docUrl .
      ?s <uri://opensheffield.org/properties#permitType> ?type .
      ?s <uri://opensheffield.org/properties#permitSection> ?section .
    }
    order by ?s
