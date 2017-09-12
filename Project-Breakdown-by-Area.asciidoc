MySQL Team
	• write SQL queries
	• write PHP libraries to interface with PHP Team
		○ i.e. void int getBuildingID(double lat, double long) { return buildID;}
		○ getSchool()
		○ getTextList()
		○ Etc
	• Create databases for
		○ Unique ID's for each school
		○ Unique ID's for each building within a school
		○ User Data (first, last, school, phone, etc)

PHP Team
	• Collect data from the Front-End Team, process it, and request data from SQL interfaces
	• Create JSON interface for the Front-End Team

Front-End Team
	• Collect data and POST data to the PHP interfaces
	• Route user around the website based on the data received from the PHP Team
	• Display maps and emergency info to the user

