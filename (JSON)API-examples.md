This page serves as a discussion board for the various API definitions we're considering and the pros and cons of each. The first discussion point is the GL transaction resource.

# REST (non-JSONAPI)

A GL transaction API, when modelled as a REST resource might look like:

```json
{
   "date": "...",
   "description": "...",
   "notes": "...",
   "lines": [
      { "account": { "accno": "...", "description": "...", "id": 12 }, "amount": 23.2, "curr": "EUR", ... },
      { "account": { "accno": "...", "description": "...", id: 11 }, "amount": -23.2, "curr": "EUR", ... },
   ],
   "created": {
     "date": "...",
     "by": "...",
   },
   "approved": { ... }
```
