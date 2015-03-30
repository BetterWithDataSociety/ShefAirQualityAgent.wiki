
Schools

http://education.data.gov.uk/sparql/education/query.html

    select ?p ?o
    where {
        <http://education.data.gov.uk/id/school/100851> ?p ?o
    }

[Run Query](http://education.data.gov.uk/sparql/education/query?query=select+%3Fp+%3Fo%0D%0Awhere+%7B%0D%0A%3Chttp%3A%2F%2Feducation.data.gov.uk%2Fid%2Fschool%2F100851%3E+%3Fp+%3Fo%0D%0A%7D&output=text&stylesheet=xml-to-html.xsl)

# List all schools

    select ?schoolUri
    where {
      ?schoolUri a <http://education.data.gov.uk/def/school/School>
    }


    select ?schoolUri ?name ?lat ?lon
    where {
      ?schoolUri a <http://education.data.gov.uk/def/school/School> .
      ?schoolUri <http://www.w3.org/2003/01/geo/wgs84_pos#lat> ?lat .
      ?schoolUri <http://www.w3.org/2003/01/geo/wgs84_pos#long> ?lon .  
     ?schoolUri <http://education.data.gov.uk/def/school/districtAdministrative>     <http://statistics.data.gov.uk/id/local-authority-district/00CG> .
      ?schoolUrl <http://www.w3.org/2000/01/rdf-schema#label> ?name .
    }

