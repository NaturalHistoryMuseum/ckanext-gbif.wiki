A new column - DQI
ENUM - 
N/a
Unknown (I need to change script to set to null on update)
Bad - tacon match none, BASIS_OF_RECORD_INVALID, TYPE_STATUS_INVALID
OK - any other error 
Good - no error


Command

On cron, look up records with status=Unknown.
If dataset has not updated by GBIF, cancel.
Otherwise, update each record.



action - ID & Error.
Errors mapped to DQI status code.


Front end:

Traffic lights on grid.
UI for search
Record page
GBIF tab - record view + list of errors.
New stats graph.

Metrics for errors over time.

