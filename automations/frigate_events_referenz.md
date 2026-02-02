# Frigate Events Referenz

## Verfügbare Binary Sensors pro Kamera

| Sensor | Beschreibung | Empfindlichkeit |
|--------|-------------|-----------------|
| `binary_sensor.<kamera>_motion` | Pixel-basierte Bewegungserkennung | Sehr hoch (anfällig) |
| `binary_sensor.<kamera>_all_occupancy` | Beliebiges Objekt erkannt | Mittel |
| `binary_sensor.<kamera>_person_occupancy` | Person erkannt | Niedrig |
| `binary_sensor.<kamera>_car_occupancy` | Auto erkannt | Niedrig |
| `binary_sensor.<kamera>_dog_occupancy` | Hund erkannt | Niedrig |
| `binary_sensor.<kamera>_cat_occupancy` | Katze erkannt | Niedrig |

## Warum "Motion" zu anfällig ist

Der `motion` Sensor reagiert auf:
- Schatten von Wolken
- Bewegende Blätter/Äste
- Regen/Schnee
- Insekten vor der Kamera
- Lichtreflexionen

## Empfehlung: "Occupancy" verwenden

Der `all_occupancy` Sensor reagiert nur, wenn Frigate tatsächlich ein **Objekt erkennt**:
- Personen
- Fahrzeuge
- Tiere

Dies reduziert Fehlalarme drastisch.

## Frigate MQTT Events (Alternative)

Falls du MQTT-Events direkt verwenden möchtest:

```yaml
trigger:
  - platform: mqtt
    topic: "frigate/events"
    value_template: "{{ value_json.type }}"
    payload: "new"
```

## Kamera-Namen anpassen

Ersetze `vorgarten_kamera` mit dem Namen deiner Frigate-Kamera:
- In Frigate Config: `cameras: vorgarten_kamera:`
- Entity wird: `binary_sensor.vorgarten_kamera_all_occupancy`
