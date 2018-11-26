At 24.08.2017 we (@paneq, @yashke, @mpraglowski and @pawelpacana) gathered together to hack on the project:
- we managed to brainstorm on new database model to support concurrency better and allow cheap linking od events between streams
- work on rspec matchers has been started
- work on active job wrapper for handlers has begun (so that sync handlers are inline, async handlers can use whatever background job is available and all handlers have same interface)
- issue with failing migration on Rails 5.1 has been resolved
- project adopted C4 development model, we're still learning it ;)
- existing contributors have been invited to RailsEventStore organization

We've collected some ideas that may become interesting topics to research and implement:
- rely on active_job in rails_event_store (for both sync and async handlers)
- dynamic serializers (JSON, XML)
- live event console (action_cable?) and event/stream browser with filtering
- correlation_id to figure out related events and side effects of request
- partitioning events into streams based on metadata (i.e. all events from the same IP, with the same correlation_id, for the same user, etc.)
- rspec matchers
- AS::Notifications for logging/metrics
- documenation, typical patterns when using RES, what are the guarantees in RES
- singleton async handler
- support for versioned events in RES
- support for YAML configuration of subscribers
- is there any benefit of returning enumerable in read_* methods of client
