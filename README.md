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

### Kalman filter

Use `kalman` in the same `filters` list as the other filters:

```yaml
sensor:
  - platform: filter_ex
    name: "Temperature estimated"
    entity_id: sensor.temperature_source
    filters:
      - filter: kalman
        sensor_accuracy: 0.5
```

- `sensor_accuracy` is required. Enter the positive accuracy from the datasheet
  in the source sensor's units. For ±0.5 °C, enter `0.5`. The filter treats this
  value as an estimate of the measurement standard deviation and uses its square
  as the measurement variance. Smoothing does not correct a systematic offset.
- `process_noise` is optional. It is the variance of changes in the underlying
  signal per measurement, in squared sensor units. The default is
  `0.01 × sensor_accuracy²`. A higher value tracks changes faster. A lower value
  smooths more. Zero models a constant signal.
- `precision` is optional and defaults to `2`. It rounds the output while the
  internal estimate keeps its full precision.

The first valid reading initializes the estimate. The filter advances once per
source update, so the response in seconds depends on the update frequency.
Forced refreshes from `max_sub_interval` reuse the last estimate without counting
the same reading again.
