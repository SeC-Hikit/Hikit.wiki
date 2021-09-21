# v1.0 "Giovo"
## Features

### "Raw" Trails model
- Support to "Raw" trail singe+bulk .gpx format upload
- Raw trail deletion
- Data reading
  - By Realm
  - By ID

### Trails
- Trail model 
  - General data (description, trail code, ...)
  - Hiking data (official eta, difficulty, ...)
  - MTB data (official eta, portage, feasibility ...)
  - Places records 
- Automatic calculation of distance, positive elevation gain, negative elevation difference and ETA (Tobler's hiking algorithm)
- Automatic detection and connection of trails via "crossways"
- Trail data import 
- Support to geolocation functionalities
  - Find by coordinates + radius
  - Intersection point discovery with any other 2d line
- Find functionalities
  - By Realm
  - By ID
  - By related place
- Advanced find options
  - Three level of precision to provide less throughput and better performance (Ramer-Douglas-Peucker algorithm)
  
### Places
- Place model
  - General meta-data (name, description, type, tags ...)
  - Keeping track of what trails are crossing the place
- Support to geolocation by coordinates + radius
- Find functionalities
  - By Realm
  - By ID
  - By name or tags (alternative names)


### Reporting
#### Issue Reporting
- Reported Issue model
  - General data (description, location, trail...)
  - Contact data (email, telephone, ...)
- Activation by email
- Reported issue management (create/update/delete + upgrade to Accessibility Notification)

#### Accessibility Notification
- Accessibility Not. Model 
  - Issue Reporting data (General + Contact)
  - Presented on trails during browsing
- Acc. Not. Management (create/update/delete + Resolve)


