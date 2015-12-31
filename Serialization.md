## JSON
To send JSON responses to the client from a service, two things are required:

1. A module like "org.glassfish.jersey.media:jersey-media-json-jackson1" must be included, as a dependency, in the project.
1. The service must be annotated with ``@Produces({ MediaType.APPLICATION_JSON })``.

### Jackson

### Custom Serialization