ValueStream works by subscribing to events from multiple different sources.  It does this by exposing a webhook per event source.

<< INSERT DIAGRAM ON EVENT TOPOLOGY >>

## What is an Event? 

An event is an action.  It happens at a point in time.  

Events represent states of a single logical action.  When these states are connected through an "identifier" they can be recorded as a single operation.  This operation is called a [Span](https://opentracing.io/docs/overview/spans/).

To make this more concrete consider the case of baking.  In order to bake materials need to be gathered & prepared, they need to be combined in a certain way and finally baked. If you don't like a messy kitchen the final step may be cleaning everything up.

<< INSERT DIAGRAM OF EVENTS REQUIRED TO BAKE >>

Single logical operation of "baking" is composed of multiple discreet steps.  Pots and pans and ingredients could be got out actually baking. Dishes could be cleaned up without baking as well.  In order to bake there has to be a logical "start" and a logical "end":

<< Diagram Start and End with aa reference to the logical concept of baking >>



## Sources

| Source  | Integration                                                                           |
|---------|---------------------------------------------------------------------------------------|
| Github  | [Webhooks](https://developer.github.com/webhooks/#events)                             |
| Jenkins | [statistics-gatherer-plugin](https://github.com/jenkinsci/statistics-gatherer-plugin) |


## Types

Each Event Source supports different types of event

