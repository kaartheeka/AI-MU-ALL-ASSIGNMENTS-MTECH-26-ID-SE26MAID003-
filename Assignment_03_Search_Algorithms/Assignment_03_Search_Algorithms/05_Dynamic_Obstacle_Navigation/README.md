# Dynamic Obstacle Navigation

## Objective

To study dynamic environments in which obstacle locations change over time and understand the need for continuous observation and replanning.

## Problem Description

Unlike static environments, dynamic environments contain obstacles whose positions may change during operation. Previously available paths may become blocked as the environment changes.

## Methodology

The general approach involves:

1. Observing the environment.
2. Updating the internal environment representation.
3. Evaluating available actions.
4. Responding to environmental changes.
5. Repeating the observation process.

## Features

- Grid-based environment
- Random obstacle generation
- Changing obstacle locations
- Visualization at different time steps
- Occupied cell calculation

## Static and Dynamic Environments

| Static Environment | Dynamic Environment |
|---|---|
| Fixed obstacles | Changing obstacles |
| Known environment | Partially known environment |
| Offline planning | Online decision-making |
| Fixed environment model | Updated environment model |

## Technologies Used

Python, NumPy, Matplotlib and Google Colab.

## Limitations

The current program demonstrates environmental changes. It does not implement a complete dynamic robot navigation or replanning system.

## Conclusion

Dynamic environments require continuous observation and adaptation because the availability of paths can change over time.
