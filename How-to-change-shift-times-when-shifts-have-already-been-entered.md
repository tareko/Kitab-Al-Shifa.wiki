1. Put an expiry on the old time
2. Put in a new shift type
3. Do an update like so:
`UPDATE shifts SET shifts_type_id = '39' WHERE shifts_type_id = 36 AND date >= '2017-08-01'`

Where:
* '39' = the new shifts_type_id
* '36' = the old shifts_type_id
* '2017-08-01' = the start date of the change