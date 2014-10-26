Info on how to do this here::
http://data-gov.tw.rpi.edu/wiki/How_to_render_SPARQL_results_using_Google_Visualization_API

and here

http://www.revelytix.com/?q=content/using-google-visualizations-display-sparql-results-0


This URL [Which relies on XSLT Transforms being enabled in Virt] gets data in a form easily consumable by google visualisation API

[[http://apps.opendatasheffield.org/sparql?default-graph-uri=&query=select+%3Fsensor+%3Fmeasures+%3Fmeasuredesc+where+%7B%0D%0A++%3Fsensor+%3Chttp%3A%2F%2Fpurl.oclc.org%2FNET%2Fssnx%2Fssn%23MeasurementProperty%3E+%3Fmeasures+.%0D%0A++%3Fsensor+a+%3Chttp%3A%2F%2Fpurl.oclc.org%2FNET%2Fssnx%2Fssn%23SensingDevice%3E+.%0D%0A++%3Fmeasures+%3Chttp%3A%2F%2Fpurl.org%2Fmetadata%2Fdublin_core%23Title%3E+%3Fmeasuredesc%0D%0A%7D%0D%0Alimit+100&timeout=0&debug=on&xslt-uri=http://www.jenitennison.com/visualisation/data/SRXtoGoogleVisData.xsl)]]