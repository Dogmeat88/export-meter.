# Export Meter
Display power import/export via an RGB LED strip/ring

## Hardware
 * [ESP32-WROOM-32D](https://s.click.aliexpress.com/e/_DnBZ0rd)
 * [WS2812 Pixel Ring](https://s.click.aliexpress.com/e/_DFNlQ3H)

## Images
![Case Parts](./assets/case-photo.png)
![Case Parts](./assets/case-parts.png)

## Home Assistant integration - example automation
```
alias: Map Export to LED
description: ''
trigger:
  - platform: state
    entity_id:
      - sensor.emoncms_grid_consumption
condition: []
action:
  - service: number.set_value
    entity_id: number.percentage_input
    data:
      value: |
        {% set power = states('sensor.emoncms_grid_consumption')|float %}
        {% set max_power = 1500.0 %}
        {% set min_power = max_power *-1 %}
        {% if power < min_power %}
          {{ -100.0 }}
        {% elif power > max_power %}
          {{ 100.0 }}
        {% else %}
          {% if power > 0 %}
            {{ power / max_power * 100 }}
          {% else %}
            {{ power / min_power * -100 }}
          {% endif %}
        {% endif %}
mode: ''
```