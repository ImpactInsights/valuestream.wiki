At its core, ValueStream operates by listening to events from many [popular software engineering tools](./Events#sources).

<p align="center">
  <img src="https://user-images.githubusercontent.com/321963/70324408-69f43c00-17fd-11ea-9b81-9b247f8b78cf.png" width="500px">
</p>

It parses these events and standardizes them into a [uniform event format](https://opentracing.io/specification/).  This allows aggregating and querying events across all data sources. 


<<< SHOW individuals sources with a ValueStream event layer on top >>>

ValueStream is able too interpret these events and then to save them in a source agnostic format.  This provides a uniform view into events.  
