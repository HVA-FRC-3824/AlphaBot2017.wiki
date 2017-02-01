What kinds of things to send
	• single event
	• periodic events
	• all the time events

What kind of data
	• Strings
	• Numbers
	• ID (string) - what module does the log come from

What would a log request look like?
	• log_value(ID, descriptor, value, mult)
	• log_string(ID, string)
	• log_array(ID, descriptor, array, mult)

How would this display?
	• log_value
		○ 20170131 190856: ID:  descriptor = value
	• log_string
		○ 20170131 190856: ID:  string
	• log_array
		○ 20170131 190856: ID:  array[0], array[1], array[2], array[3]...
