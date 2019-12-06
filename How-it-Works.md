At its core, ValueStream operates by listening to events from many [popular software engineering tools](./Events#sources).

<p align="center">
  <img src="https://user-images.githubusercontent.com/321963/70324408-69f43c00-17fd-11ea-9b81-9b247f8b78cf.png" width="500px">
</p>

ValueStream parses these events and standardizes them into a [uniform event format](https://opentracing.io/specification/).  This allows aggregating and querying events across all data sources. 

The above describes the [Events](./Events) level and enables seeing which actions are happening in a software delivery pipeline at any given time:

<p align="center">
  <img src="https://user-images.githubusercontent.com/321963/70324841-8cd32000-17fe-11ea-80fc-7587da9120a4.png" width="500px">
</p>

ValueStream is also able to tie events together into traces.  This is a layer on top of events and can be used to model a ValueStream and show the Why (causality) of what caused an event in the first place:

<p align="center">
  <img src="https://user-images.githubusercontent.com/321963/70324842-8f357a00-17fe-11ea-84fb-69d4dd076ed9.png" width="500px">
</p>


<p align="center">
  <img src="https://user-images.githubusercontent.com/53025024/61565404-ed77e100-aa46-11e9-89f7-56ba7ba694ad.png" width="500px">
</p>