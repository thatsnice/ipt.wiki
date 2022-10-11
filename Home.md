Welcome to the IPT wiki!

IPT is a collection of tools for fetching, normalizing and publishing real-world event information, such as when/where a party was/is/will be.

## Dependencies

- [Schema.org], especially [Event](https://schema.org/Event).
- Some graph database, not yet chosen
- NodeJS and CoffeeScript

## Components

- Configuration manager
  - CRUD for
    - admin info (users, authz, authn, etc.)
    - event sources
    - aggregations/associations
    - engine preferences (pull frequency, expiration policies, etc)

- Fetcher
  - Maps a source of events and transformation information to the events it produces
  - Consumes
    - a URL 
    - a transformer
  - Produces
    - normalized event data

- Transformer
  - Maps raw data to event(s)
  - Consumes
    - event data
    - transformation descriptions
  - Produces
    - Events

- Engine
  - Mechanism for running processes

- Front end
  - UI for Configuration Manager and start/stop/restart of persistent processes