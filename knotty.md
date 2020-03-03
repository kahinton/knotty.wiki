# Knotty

Knotty is designed to automatically register a number of application metrics at application startup. These include metrics around system performance, such as cpu, memory, and disk utilization, built in libraries, such as logging, and third party libraries, which currently are limited to flask and requests, with more coming soon. When designing a project with knotty, you should always ensure that it is the last project imported at runtime. This will ensure that it is able to detect all other packages that are being utilized and appropriately instantiate any methods to automatically monitor those packages.

``` python
import ...
...
import knotty
```

## Methods

The core module of knotty exposes four functions for quickly creating/updating any meters that you would like to use. These functions correlate directly to the type of the meter that you would like returned, and are named timer, counter, gauge, and histogram. These functions act as wrappers around the knotty.registry.MeterRegistry.get_meter function, and ensure that you will either get back a newly created meter with the desired name or a meter of that type previously given that name.

``` python
from knotty import timer, counter, gauge, histogram

custom_timer = timer("my_timer_name")
custom_counter = counter("my_counter_name")
custom_gauge = gauge("my_gauge_name")
custom_histogram = histogram("my_histogram_name")
```