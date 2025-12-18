Зумер (п'єзодинамікб buzzer) (GPIO 11). Пасивний п'єзо buzzer для відтворення мелодій у форматі RTTTL.

### Конфігурація
```yaml
output:
  - platform: gpio
    pin: 46
    id: display_power
  
  - platform: ledc
    pin: 11
    id: rtttl_out

rtttl:
  output: rtttl_out
  id: my_rtttl
  on_finished_playback:
    - logger.log: 'Мелодія закінчилась!'
```

### Використання в кнопках
```yaml
- button:
    id: mario_button
    checkable: false
    widgets:
      - label:
          text: "Mario"
    on_click:
      - if:
          condition:
            rtttl.is_playing:
              id: my_rtttl
          then:
            - rtttl.stop:
                id: my_rtttl
          else:
            - rtttl.play:
                id: my_rtttl
                rtttl: 'mario:d=4,o=5,b=100:16e6,16e6,32p,8e6,16c6,8e6,8g6,8p,8g,8p,8c6,16p,8g,16p,8e,16p,8a,8b,16a#,8a,16g.,16e6,16g6,8a6,16f6,8g6,8e6,16c6,16d6,8b,16p,8c6,16p,8g,16p,8e,16p,8a,8b,16a#,8a,16g.,16e6,16g6,8a6,16f6,8g6,8e6,16c6,16d6,8b'
```

**Як працює:**
- Перше натискання → грає мелодію
- Повторне натискання → зупиняє відтворення
- Використовується `ledc` (PWM) для генерації тонів
- Підтримує формат RTTTL (Ring Tone Text Transfer Language) https://esphome.io/components/rtttl/