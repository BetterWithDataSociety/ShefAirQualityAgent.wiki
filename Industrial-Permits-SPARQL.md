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
