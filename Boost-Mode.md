# Description

Boost mode was invented to make the PID a bit easier, since heating a big volume of water is a bit tricky using a classic PID.

Boost mode is intended to be used for the first step of heating the water, it ignores PID unit a certain % is reached, after that Boost Rest is engaged and we wait until the temperature starts to drop, at that point the PID values are reset and the regular PID is started, this PID will then only be responsible for heating a smaller range and keeping the temp correct, high overshoot will be avoided if the % is configured properly.

# Configuration

Boost mode needs to be configured in 2 places

1. PID Settings -> Boost Until %
2. Schedules -> Edit First Step -> Allow Boost ✓
