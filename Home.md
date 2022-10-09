Welcome to the IPT wiki!

IPT is a collection of tools for fetching, normalizing and publishing real-world event information, such as when/where a party was/is/will be.

## Dependencies

- [Schema.org], especially [Event](https://schema.org/Event).
- Some graph database, not yet chosen
- NodeJS and CoffeeScript

## Components

- Fetcher
  - Consumes
    - a URL 
    - a transformer
  - Produces
    - normalized event data

- Transformer
  - Consumes
    - event data
    - transformation descriptions
  - Produces
    - Events

- Aggregator/Persistence/Editor (it may be possible to split this up)
  - Get/Put/Delete/Query objects and relationships