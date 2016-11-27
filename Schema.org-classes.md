## Main Schema.org classes that used as domain objects inside the app

### Person
* **givenName (Text)** _Given name. In the U.S., the first name of a Person. This can be used along with familyName instead of the name property._

* **familyName (Text)** _Family name. In the U.S., the last name of an Person. This can be used along with givenName instead of the name property_

* **image (URL)** _An image of the item. This can be a URL or a fully described ImageObject._
* **address (Text)** _Physical address of the item._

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