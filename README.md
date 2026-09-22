# Extended Filter Sensor for Home Assistant

**Filter Extended** is a modified and backward-compatible version of the built-in [`filter`](https://www.home-assistant.io/integrations/filter) integration.  
It fixes [#154014](https://github.com/home-assistant/core/issues/154014#issuecomment-3388830668) and extends functionality for time-based filtering.

---

## 🧩 Key Fixes and Improvements

### 🕒 Time-Based Filter Reliability
- Correct handling of **time-dependent filters** (SMA, EMA) for **unevenly spaced data**, following *Eckner’s algorithm*.  
- Filters now properly converge to the source sensor value when the input stabilizes.

### 🔁 Forced Update Mechanism (`max_sub_interval`)
- Adds an **optional** configuration parameter for time-dependent filters.  
- Ensures regular forced updates even when the source value does not change, preventing stale output.  
- When omitted, behavior is **identical to the original integration**.

### 📡 Kalman Filter
- New `kalman` filter for smoothing noisy numeric sensors (e.g. temperature, distance, weight) with a 1‑D Kalman filter.
- `sensor_precision` configures how much the filter trusts the source sensor: it is the standard deviation of that sensor's own measurement noise, in the sensor's unit. Lower values mean a more precise sensor whose readings are followed closely; higher values mean a noisier sensor whose readings are smoothed more aggressively.
- `process_noise` (optional) controls how quickly the estimate is allowed to track real changes in the underlying value; the default is conservative and suits slowly-changing physical quantities.

---

## ⚙️ Installation (via HACS)

1. Add this repository as a **custom repository** in HACS.  
2. Search for **Filter Extended** and install it.  
3. Restart Home Assistant.

---

## 🧾 Example Configuration

```yaml
sensor:
  - platform: filter_ex
    name: "Temperature filtered"
    entity_id: sensor.temperature_source
    max_sub_interval: "00:10:00" # "hh:mm:ss"
    filters:
      - filter: time_simple_moving_average
        window_size: "01:00" # "hh:mm"
        precision: 2
```

### Kalman filter example

```yaml
sensor:
  - platform: filter_ex
    name: "Distance filtered"
    entity_id: sensor.ultrasonic_distance
    filters:
      - filter: kalman
        sensor_precision: 0.5   # sensor's own noise (stddev, in sensor units)
        process_noise: 0.001    # optional, defaults to 0.001
        precision: 2            # optional, rounds the filtered output
```

