This page serves as a discussion board for the various API definitions we're considering and the pros and cons of each. The first discussion point is the GL transaction resource.

# REST (non-JSONAPI)

A GL transaction API, when modelled as a REST resource might look like (without HATEOAS):

```json
{
   "id": 9,
   "date": "...",
   "description": "...",
   "notes": "...",
   "lines": [
      { "account": { "accno": "...", "description": "...", "id": 12 }, "amount": 23.2, "curr": "EUR",  },
      { "account": { "accno": "...", "description": "...", "id": 11 }, "amount": -23.2, "curr": "EUR",  },
   ],
   "created": {
     "date": "...",
     "by": "...",
   },
   "approved": {  }
```

# REST (JSONAPI)

The same resource could look like:

```json
{
   "data": {
      "id": 9,
      "type": "gl-transaction",
      "attributes": {
         "date": "...",
         "description": "...",
         "notes": "...",
         "lines": [
            { "account": { "accno": "...", "description": "...", "id": 12 }, "amount": 23.2, "curr": "EUR",  },
            { "account": { "accno": "...", "description": "...", "id": 11 }, "amount": -23.2, "curr": "EUR",  },
         ],
      }
   },
   "meta": {
      "created": {
         "date": "...",
         "by": "...",
      },
      "approved": {  }
   }
}
```