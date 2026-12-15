# Quickstart: Get the Current Temperature

Use this guide to request the current air temperature for a location from Open-Meteo's Forecast API.

## Send a Request

Open a terminal and run:

```text
curl.exe "https://api.open-meteo.com/v1/forecast?latitude=52.52&longitude=13.41&current=temperature_2m&temperature_unit=fahrenheit"
```

This example uses coordinates for Berlin. The request asks for the current air temperature in Fahrenheit.

No API key is required for non-commercial use.

## Understand the Response

The API returns JSON. The response includes a `current` object with the requested temperature and the time associated with it.

This excerpt was captured on December 15, 2026. The time and temperature change with each request; other response fields are ommitted.

```json
{
    "current_units": {
        "temperature_2m": °F"
    },
    "current": {
        "time": "2026-12-15T22:15",
        "interval": 900,
        "temperature_2m": 50.6
    }
}
```

## Request Parameters

- `latitude` and `longitude` identify the location.
- `current-temperature_2m` requests the current air temperature at 2 meters above ground.
- `temperature_unit=fahrenheit` asks for Fahrenheit values.

For definitions of the parameters in this request, see the [API Reference](api-reference.md).
For more parameters and details, see the [Open-Meteo Forecast API documentation](https://open-meteo.com/en/docs).
