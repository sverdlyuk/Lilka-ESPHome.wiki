
```
binary_sensor:
  - platform: homeassistant
    id: bathroom_light
    entity_id: light.tz3000_qewo8dlz_ts0013_light
    internal: true
    on_state:
      - lvgl.widget.update:
          id: bathroom_button
          state:
            checked: !lambda 'return id(bathroom_light).state;'
```