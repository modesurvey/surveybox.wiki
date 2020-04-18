SurveyBox uses Firestore to store data. Firestore uses a nosql model for data storage and retrieval. It is very similar to a json document in its key-value structure however its data types are more extensive. Firestore is related to Firebase (in fact Firestore is built off the same engine as Firebase), but Firestore solves many issues that Firebase had, so when looking up any documentation or API reference make sure it is referencing the right one.

For surveybox, the data schema has the notion of 4 different entities.

* Account
* Location
* Stream
* Event

The entities are arranged into 2 different structures: accounts and streams. Relationship between these entities is:

* Account -> Location (One account has 1 or more locations)
* Stream <-> Location (Each stream is associated with one location)
* Stream -> Events (Each stream has many events)

The data available for each entity and the datatype is as follows:

Account

 - name: str
The name of the account is something like "Bulldog News" or "Cafe Allegro".

Location
 - name: str
 - coords: geopoint

The name of the location is a unique identifier for a certain brick-and-mortar location associated with the account. Most businesses will only have one, but this structure allows for flexibility.

Stream
 - name: str
 - location (document reference)

Each location may have more than one stream for example if there is more than one register or they are using more than one box for different surveys. The location is a reference to a specific location document via its id. This means that a location can have more than one stream, but a stream cannot apply to more than one location (or account).

Event
 - timestamp: timestamp
 - type: str

The timestamp type is essentially a wrapper around an epoch timestamp. On the web portal, the time will appear as human readable and will be shifted to the timezone the browser is in. Using a client library the information will be pulled down in an appropriate type. In python this type is, DatetimeWithNanoseconds, which is a custom subclass of the standard datetime class. Note that when updating the data, if the datetime object is naive, the time should be relative to UTC. Otherwise the local time and timezone can be used and it will be converted to the appropriate UNIX style timestamp. The type marks the event with the appropriate trigger tag, i.e. a certain response of "walk", "bike", etc.