# Room API Model

## Examples

### Room with TRV & Room Stat

```json
{
  "id": 1,
  "ManualSetPoint": 120,
  "ScheduleId": 1,
  "ComfortModeScore": 4873,
  "HeatingRate": 2077,
  "RoomStatId": 5,
  "SmartValveIds": [
    1
  ],
  "Name": "Hall",
  "Mode": "Auto",
  "DemandType": "Modulating",
  "WindowDetectionActive": false,
  "ControlSequenceOfOperation": "HeatingOnly",
  "HeatingType": "HydronicRadiator",
  "CalculatedTemperature": 201,
  "CurrentSetPoint": 180,
  "PercentageDemand": 0,
  "ControlOutputState": "Off",
  "WindowState": "Closed",
  "SetpointOrigin": "FromSchedule",
  "DisplayedSetPoint": 180,
  "ScheduledSetPoint": 180,
  "RoundedAlexaTemperature": 200,
  "EffectiveMode": "Auto",
  "PercentageDemandForItrv": 0
}
```

### Room with no devices

```json
{
  "id": 3,
  "ScheduleId": 3,
  "HeatingRate": 1200,
  "Name": "Bedroom",
  "Mode": "Auto",
  "WindowDetectionActive": false,
  "ControlSequenceOfOperation": "HeatingOnly",
  "HeatingType": "HydronicRadiator",
  "CalculatedTemperature": -32768,
  "CurrentSetPoint": 210,
  "SetpointOrigin": "FromSchedule",
  "DisplayedSetPoint": 210,
  "ScheduledSetPoint": 210,
  "Invalid": "NothingAssigned",
  "EffectiveMode": "Auto"
}
```

## Fields

| Name | Type | Optional | Values |  Description |
|------|------|:------:|---|---|
| `id` | number |  | | |
| `Name` | string | | | Display name of room |
| `Invalid` | string | ✔ | `NothingAssigned` | Invalid rooms are not shown in Wiser app |
| `WindowState` | string | ✔ | `Open`, `Closed` | Based on sensor heuristics |
| `WindowDetectionActive` | boolean | | | Whether window detection heuristics are enabled |
| `CalculatedTemperature` | number | ✔ | `125`, `200` | Current temperature |
| `CurrentSetPoint` | number | ✔ | `180` | Current target temperature |
| `RoundedAlexaTemperature` | number | ✔ | `195` | Current temperature rounded to 0.5º |
| `HeatingType` | string | | `HydronicRadiator` | |

## Notes

* All temperatures are (ºC * 10) - so `195` = 19.5ºC 
* `CalculatedTemperature` will be `-32768` if the room is invalid.