Welcome to the asphalt wiki!

This wiki is going to be weak at first. Possibly always. But it's a place to put stuff. So, yeah.

## Data model

### User
User data. Links to a list of Visits.

```js
{
  "name": String,
  "visits": Array // either array of visits or array of IDs of visits
}
```

### Visit
Details about a user's experience at a Place. Primarily the two main questions, plus some notes.

```js
{
  "place": String, // id of a place record
  "wouldRecommend": Boolean, // specifically, would recommend to a friend
  "wouldGoAgain": Boolean,
  "notes": String // arbitrary string containing a user's notes
}
```

### Place

Details about a restaurant. Things such as name, address, phone number. Hopefully this is filled out by some other API. The only thing that we actually care about for use of the app is where this falls on the map (coords). Places (in our data) may be as simple as a map of IDs -- an ID for us to point at, and IDs for us to call Google or Yelp or whatever. What's returned to the front-end should be something like:

```js
{
  "id": String,
  "name": String,
  "location": {
    "address": String // or a structure object
    "latitude": String
    "longitude": String
  },
  // ... other useful details?
}
```