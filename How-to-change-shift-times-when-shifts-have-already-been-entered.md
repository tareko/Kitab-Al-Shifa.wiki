1. Put an expiry on the old time
2. Put in a new shift type
3. Do an update like so:
`UPDATE shifts SET shifts_type_id = '39' WHERE shifts_type_id = 36 AND date >= '2012-08-01'`