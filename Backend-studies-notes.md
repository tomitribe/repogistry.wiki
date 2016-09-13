= Elasticsearch as backend

Elasticsearch provides a direct JSON mapping so sounds natural to store Swagger documents.

It doesn't provide the auditing feature (keep history of all revisions of a document) but has versioning so we can simply have in an index two types:

- main
- history

The history type would keep all revisions and the main one only the current snapshot (technically it is optional but really easier to handle in prod and allows to simplify the code when rotating).

Only trick there is to handle the version field to avoid concurrent update...JPA does it OOTB but with a JAX-RS frontend you still need to do it *manually* so doesn't change much for us in our architecture.

However swagger design has a big pitfall for Elasticsearch: types are not constants:

    {"error":{"root_cause":[{"type":"mapper_parsing_exception","reason":"failed to parse"}],"type":"mapper_parsing_exception","reason":"failed to parse","caused_by":{"type":"illegal_argument_exception","reason":"mapper [paths./partners/{countryCode}.get.parameters.default] of different type, current_type [long], merged_type [string]"}},"status":400}

Typically default field of parameter can be a boolean, int, string, .... which doesn't work in Elasticsearch for a single index. Using multiple indices for that is not really an option since it will make the querying very hard and wouldn't quarantee it doesn't happen in the history.