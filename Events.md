ValueStream works by subscribing to events from multiple different sources.  It does this by exposing a webhook per event source.

<< INSERT DIAGRAM ON EVENT TOPOLOGY >>

## What is an Event? 

An event is an action.  It happens at a point in time.  

Events represent states of a single operation, the most important states are the `start` and the `end` state:

<< DIAGRAM OPERATION WITH START AND END STATE >>

  When these states are associated through an operation.  In ValueStream's data model this operation is called a [Span](https://opentracing.io/docs/overview/spans/).

A complete span is formed when both a start and an end event are received.

To make this more concrete consider the case a software ticket.  


## Sources

| Source  | Integration                                                                           |
|---------|---------------------------------------------------------------------------------------|
| Github  | [Webhooks](https://developer.github.com/webhooks/#events)                             |
| Jenkins | [statistics-gatherer-plugin](https://github.com/jenkinsci/statistics-gatherer-plugin) |


## Types

Each Event Source supports different types of event

## Datamodel

### Event

| Attribute      | Description                                                                                                                          | Source                               | Method                        | Ref  |
|----------------|--------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------|-------------------------------|------|
| span_id        | The operation that each event belongs to. ie. issue id, build id.                                                                    | client defined                       | SpanID() *string              | LINK |
| parent_span_id | (optional) The operation that causes this  current operation.                                                                        | client defined: value is a `span_id` | ParentSpanID() *string        | LINK |
| is_error       | Is this event a "failure"?                                                                                                           | integration specific                 | IsError() bool                | LINK |
| state          | The current action state ie start, end,  intermidiary                                                                                | integration specific                 | State() traces.SpanState      | LINK |
| trace_id       | (optional) How other spans can reference this span. The trace_id will be of form: `vstrace-{{ EVENT_SOURCE }}-{{ SPAN_IDENTIFIER }}` | integration specific                 | TraceID() *string             | LINK |
| tags           | Metadata about the current operation.                                                                                                | integration specific                 | Tags() map[string]interface{} | LINK |

### Span Storage

Events are stored internally until they form a complete span or until the internal span store buffer fills. 