## costs
Definition: The relative expense of the simulated process, activity or resource. Per default without unit, but can be used to compare simulations.

## time
In our output, we have several types of time with different definitions. The unit for the time values are all determined by the given reference unit (in the configuration).

### process

| Type           | Definition |
|----------------|------------|
| flow time      | The total amount of time the simulated process took to complete. |
| waiting time   | The amount of time that resources were enabled but did not begin to work yet. |
| off-time       | The amount of time that resources were idle. |
| effective time | The total time of the process subtracted by the time that no tasks were working (flow time - inactive time). |

### activity

| Type           | Definition |
|----------------|------------|
| duration       | The total amount of time the simulated process took to complete. |
| waiting time   | The amount of time that resources were enabled but did not begin to work yet. |
| resources idle | The amount of time that resources were idle. |

### resources

| Type           | Definition |
|----------------|------------|
| flow time      | The total amount of time the simulated process took to complete. |
| waiting time   | The amount of time that resources were enabled but did not begin to work yet. |
| off-time       | The amount of time that resources were idle. |
| effective time | The total time of the process subtracted by the time that no tasks were processed (flow time - inactive time). |