In general you want keep the number of `public` members in a class to a minimum. First `public` methods need to implemented and tested much more carefully than private ones. 

Third exposing the inner workings of a class unnecessarily breaks the idea of encapsulation and separation of concerns. A black box is not a black box if you can see everything inside it.

## Parameter validation and exceptions

## Testing

## Public API and semantic versioning