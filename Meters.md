# Meters

Knotty exposes four main types of meters, all designed to measure a variety of different performance factors. All meters are designed to be exported to any of the supported backend systems, with any needed transformations being handled internally before export.

All meters will ensure that they have been included in the knotty.registry.MeterRegistry when they are instantiated, however it is not advised to create any meter directly, as the creation of duplicate meters will intentionally lead to a RegistryCollisionException. Instead, it is advised to create your meters via the convenience methods provided in the main module of knotty.

## Timers

Timers are designed to wrap the execution of a function. When a timer is created, it automatically creates a companion counter that together will allow you to determine the average rate at which a function is executed. Whenever the wrapped function is called, the timer will add the execution time to its total and update its companion counter. Knotty uses timers for monitoring things such as the response time of flask APIs.

``` python
from knotty import timer
from knotty.meters import Timer # <- this is where the class actually lives

example_timer = timer("my_timer")

@example_timer.timer
def test_function():
    ...
```

## Counters

Counters are a very simple but useful type of meter that simply keep a count of how often something has happened. Counters allow you to either wrap another function and count how many times it is executed, or they can be updated manually. It is important to note that counters should only ever be increasing! If you are measuring something who's value could go up or down, use a gauge instead.

``` python
from knotty import counter

example_counter = counter("my_counter")

@example_counter.auto_count_method
def method_to_count():
    ...

example_counter.increment()          # By default increments by 1
example_counter.increment(amount=2)
```
## Gauge

Gauges are incredibly powerful meters. In knotty a gauge can either be provided a function that returns a single number value or a dictionary of number values and a tag to map each key of the dictionary to. The function is run every time metrics are exported to provide an up to date value. This is important to note as gauges that perform methods with large demands could have an adverse affect on performance, and it is suggested that these types of functions should utilize some type of caching strategy. Gauges are used heavily to provide many of the system and application performance metrics automatically configured at startup.

``` python
from knotty import gauge

example_gauge = gauge("my_gauge")

# a trivial gauge that always returns 1
example_gauge.set_gauge_function(lambda: 1)  

# creates two metrics that are split with tags (test: value_1) and (test: value_2)
example_gague.set_gauge_function(lambda: {"value_1": 1, "value_2": 2}, key_tag="test") 
```

## Histograms

Histograms allow you to track a set of values and provide some basic statistics. The histogram can either be fed values directly, or can automatically gather them from a function that returns a number directly. The histogram can also be configured for how many samples to keep, which percentiles to report, and how many bins to split data into.

``` python
from knotty import histogram

example_histogram = histogram("my_histogram")
example_histogram.set_max_data_values(10000)
example_histogram.set_percentiles([50, 75, 90, 99])
example_histogram.set_number_of_bins(10)

@example_histogram.summarize_method
def some_random_value_function() -> float:
    ...
```

## Augmentors

Augmentors are what make knotty meters incredibly powerful. All meters that decorate a function are able to define an augmentor function that is called when the meter is being updated. The augmentor function gets a reference to the meter itself, a reference to the wrapped function, and the input and output of the wrapped function. This makes it possible to dynamically alter how your meter is responding to data, and even sort through unwanted information. As an example, here is the code that is being used to track outbound http calls using requests into the meter you see registered at startup.

``` python
from knotty import timer

request_timer = timer("requests_http")
request_timer.augmentor = lambda self, method, results, *args, **kwargs: self.set_tags({"url":args[1],
                                                                                        "method":args[0],
                                                                                        "status_code": results.status_code})



