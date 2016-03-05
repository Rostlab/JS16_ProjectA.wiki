#### Description
Get the latest Tweets by keywords and count.

#### Method
GET

#### Position
/api/twitter/search/:byKeyword/:tweetCount

:byKeyword has to be replaced with the keywords. Spaces beetween keywords are allowed.
:tweetCount has to be replaced by an integer.

E.g. /api/twitter/search/Game of Thrones/3
This request will search for 3 Tweets with the keywords "Game of Thrones".

#### Results

200:
```json
{
  "created_at": "Sun Feb 28 12:36:11 +0000 2016",
  "id": 703921638534942700,
  "id_str": "703921638534942720",
  "text": "RT @wwwbigbaldhead: 🐲 awesome! Game of thrones ❤️",
  "source": "<a href=\"http://twitter.com/download/android\" rel=\"nofollow\">Twitter for Android</a>",
  "truncated": false,
  "in_reply_to_status_id": null,
  "in_reply_to_status_id_str": null,
  "in_reply_to_user_id": null,
  "in_reply_to_user_id_str": null,
  "in_reply_to_screen_name": null,
  "user": {
    "id": 465690696,
    "id_str": "465690696",
    "name": "Esposa do Hugh",
    "screen_name": "ev3ryb0dy_lies",
    "location": "São Bernardo do Campo / SP",
    "url": "http://instagram.com/pipocadaleitura",
    "description": "Só reclamo nesse site.\nE sou fãzoca.",
    "protected": false,
    "verified": false,
    "followers_count": 232,
    "friends_count": 672,
    "listed_count": 1,
    "favourites_count": 1886,
    "statuses_count": 18998,
    "created_at": "Mon Jan 16 16:48:40 +0000 2012",
    "utc_offset": -10800,
    "time_zone": "Brasilia",
    "geo_enabled": true,
    "lang": "pt",
    "contributors_enabled": false,
    "is_translator": false,
    "profile_background_color": "FFDEAD",
    "profile_background_image_url": "http://pbs.twimg.com/profile_background_images/462210291963424769/O2bB94Ie.jpeg",
    "profile_background_image_url_https": "https://pbs.twimg.com/profile_background_images/462210291963424769/O2bB94Ie.jpeg",
    "profile_background_tile": false,
    "profile_link_color": "FF7F24",
    "profile_sidebar_border_color": "FFFFFF",
    "profile_sidebar_fill_color": "DDFFCC",
    "profile_text_color": "333333",
    "profile_use_background_image": false,
    "profile_image_url": "http://pbs.twimg.com/profile_images/698829678749081600/DFeBfqxs_normal.jpg",
    "profile_image_url_https": "https://pbs.twimg.com/profile_images/698829678749081600/DFeBfqxs_normal.jpg",
    "profile_banner_url": "https://pbs.twimg.com/profile_banners/465690696/1450536268",
    "default_profile": false,
    "default_profile_image": false,
    "following": null,
    "follow_request_sent": null,
    "notifications": null
  },
  "geo": null,
  "coordinates": null,
  "place": null,
  "contributors": null,
  "retweeted_status": {
    "created_at": "Mon Jun 08 02:08:58 +0000 2015",
    "id": 607731007974965200,
    "id_str": "607731007974965248",
    "text": "🐲 awesome! Game of thrones ❤️",
    "source": "<a href=\"http://tapbots.com/tweetbot\" rel=\"nofollow\">Tweetbot for iΟS</a>",
    "truncated": false,
    "in_reply_to_status_id": null,
    "in_reply_to_status_id_str": null,
    "in_reply_to_user_id": null,
    "in_reply_to_user_id_str": null,
    "in_reply_to_screen_name": null,
    "user": {
      "id": 25460615,
      "id_str": "25460615",
      "name": "norman reedus",
      "screen_name": "wwwbigbaldhead",
      "location": "nyc",
      "url": "http://www.bigbaldhead.com",
      "description": "http://www.bigbaldhead.com",
      "protected": false,
      "verified": true,
      "followers_count": 2548484,
      "friends_count": 10207,
      "listed_count": 8612,
      "favourites_count": 6,
      "statuses_count": 10201,
      "created_at": "Fri Mar 20 04:33:46 +0000 2009",
      "utc_offset": -18000,
      "time_zone": "Eastern Time (US & Canada)",
      "geo_enabled": true,
      "lang": "en",
      "contributors_enabled": false,
      "is_translator": false,
      "profile_background_color": "1A1B1F",
      "profile_background_image_url": "http://pbs.twimg.com/profile_background_images/167393273/IMG_0002.JPG",
      "profile_background_image_url_https": "https://pbs.twimg.com/profile_background_images/167393273/IMG_0002.JPG",
      "profile_background_tile": false,
      "profile_link_color": "9266CC",
      "profile_sidebar_border_color": "181A1E",
      "profile_sidebar_fill_color": "252429",
      "profile_text_color": "666666",
      "profile_use_background_image": true,
      "profile_image_url": "http://pbs.twimg.com/profile_images/1818543354/0a7c229f-8669-408b-b0a5-6c8b99f90749_normal.png",
      "profile_image_url_https": "https://pbs.twimg.com/profile_images/1818543354/0a7c229f-8669-408b-b0a5-6c8b99f90749_normal.png",
      "profile_banner_url": "https://pbs.twimg.com/profile_banners/25460615/1430769557",
      "default_profile": false,
      "default_profile_image": false,
      "following": null,
      "follow_request_sent": null,
      "notifications": null
    },
    "geo": null,
    "coordinates": null,
    "place": null,
    "contributors": null,
    "is_quote_status": false,
    "retweet_count": 2381,
    "favorite_count": 5099,
    "entities": {
      "hashtags": [],
      "urls": [],
      "user_mentions": [],
      "symbols": []
    },
    "favorited": false,
    "retweeted": false,
    "filter_level": "low",
    "lang": "en"
  },
  "is_quote_status": false,
  "retweet_count": 0,
  "favorite_count": 0,
  "entities": {
    "hashtags": [],
    "urls": [],
    "user_mentions": [
      {
        "screen_name": "wwwbigbaldhead",
        "name": "norman reedus",
        "id": 25460615,
        "id_str": "25460615",
        "indices": [
          3,
          18
        ]
      }
    ],
    "symbols": []
  },
  "favorited": false,
  "retweeted": false,
  "filter_level": "low",
  "lang": "en",
  "timestamp_ms": "1456662971515"
}
```

400
```json
{
  "message": "Error.",
  "error": "Custom error message appears here."
}
```
