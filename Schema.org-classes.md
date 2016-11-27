## Main Schema.org classes that used as domain objects inside the app

# Person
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
# CreativeWork

* **headline (Text)** - Headline of the article.