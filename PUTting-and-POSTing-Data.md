### Adding a new Campaign

Adding a new campaign can be done by using the Route defined in [Routes > Campaigns](#campaigns). You can include the following data in the request body:

```json
{
    "name": String,
    "description": String,
    "players_min": int,
    "players_max": int,
    "complexity": int range 0-2,
    "place": String,
    "time": String,
    "content_warnings": String,
    "ruleset": String,
    "campaign_length": int range 0-2,
    "language": int range 0-2,
    "character_creation": String,
    "briefing": String,
    "notes": String,
    "image_url": optional String
}
```

#### Campaign parameters

Most of the parameters, such as name, description, notes etc. should be pretty self-explanatory. However, some parameters require some more explanation. If a parameter isn't specified as "optional", it must be present and have a value in the request body.

**complexity**  
An integer value, ranging from 0-2.

- 0: Easy
- 1: Medium
- 2: Hard

**ruleset**  
A foreign key, which in this case is the primary key of the `ruleset` Table.

**campaign_length**  
An integer value, ranging from 0-2

- 0: Short
- 1: Medium
- 2: Long

**language**  
An integer value, ranging from 0-2

- 0: English
- 1: German
- 2: German and English

**image_url**  
The image URL has to be a direct link to an image.

#### Post-creation

After the campaign has been created, it is recommended to also do the following things, in order:  

1. If a message has been sent by the Discord Bot endpoint (for example to advertise the newly created campaign), set the `message_id` attribute using the corresponding [route](#campaigns).
2. Set the DM attribute, as documented under the campaign routes.
3. If enrollment has concluded/the campaign is full, provide an option to mark the campaign as active.
4. Do not forget to provide an option to mark the campaign as finished.

### About Users

"Users" in the context of this application are unique Discord Accounts. When we talk about a users' ID, what we actually mean is their Discord Account ID. A user has the following attributes:

- id: Discord account id. Integer.
- name: Name of the User Account. Either empty or a String.
- access_level: Integer between 0 and 3. 0 meaning 'Guest', 1 meaning 'Player', 2 meaning 'DM' and 3 meaning 'Admin'.

There are two more attibutes coded into the Database model.

- player_in: Many to Many Relationship of User IDs and Campaign IDs, to keep track of the campaigns a User is enrolled in.
- dm_of: Similar to player_in. Does not keep track of the campaigns a User is enrolled in, but rather what campaigns a User is DM of.

These two attributes require JOIN statements to access and cannot be serialized to JSON using the SerializerMixin.