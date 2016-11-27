## Main Schema.org classes that used as domain objects inside the app

## Person
A person (alive, dead, undead, or fictional).
* **givenName (Text)** - Given name. In the U.S., the first name of a Person. This can be used along with familyName instead of the name property.
* **familyName (Text)** - Family name. In the U.S., the last name of an Person. This can be used along with givenName instead of the name property
* **image (URL)** - An image of the item. This can be a URL or a fully described ImageObject.
* **address (Text)** - Physical address of the item.

### Example (JSON-LD):
```json
{
  "@context": "http://schema.org",
  "@type": "Person",
  "@id": "http://www.xyz.edu/persons/someone",
  "givenName": "Some",
  "familyName": "One",
  "image": "someone.jpg",
  "address": "Los Angeles",
}
```

***
## SocialMediaPosting 
A post to a social media platform, including blog posts, tweets, Facebook posts, etc.

* **headline (Text)** - Headline of the article.
* **about (Text)** - The subject matter of the content.
* **author (Person/Organization)** - The author of this content or rating.
* **sharedContent (CreativeWork)** - A CreativeWork such as an image, video, or audio clip shared as part of this posting.

### Example (JSON-LD):
```json
{
  "@context":"http://schema.org",
  "@type":"SocialMediaPosting",
  "@id":"https://www.pinterest.com/pin/201887995769400347/",
  "author":{
    "@type":"Person",
    "@id":"https://www.pinterest.com/ryansammy/",
    "givenName":"Ryan Sammy"
  },
  "headline":"Leaked new BMW 2 series (m235i)",
  "sharedContent":{
    "@type":"ImageObject",
    "contentUrl":"http://www.reddit.com/r/BMW/comments/1oyh6j/leaked_new_bmw_2_series.jpg
  }
}

```