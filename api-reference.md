# API Reference: Current Temperature

This page describes the Open-Meteo Forecast API parameters used in the Quickstart.

See the [official Forecast API documentation](https://open-meteo.com/en/docs) for all available parameters.

## Endpoint

`GET https://api.open-meteo.com/v1/forecast`

## Authentication

No API key is required for non-commercial use.

## Query Parameters

| Parameter          | Required for this guide | Example          | Description                                                                                                                   |
| ------------------ | ----------------------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `latitude`         | Yes                     | `52.52`          | The location's latitude in WGS84 coordinates.                                                                                 |
| `longitude`        | Yes                     | `13.41`          | The location's longitude in WGS84 coordinates. Use a negative value for locations west of Greenwich, including North America. |
| `current`          | Yes                     | `temperature_2m` | Selects the current weather values to return. This guide requests `temperature_2m`.                                           |
| `temperature_unit` | No                      | `fahrenheit`     | Sets the temperature unit. If omitted, the API returns Celsius.                                                               |

## Response Fields Used in This Guide

The response is JSON. This guide uses these fields:

| Field                          | Description                                                                                                        |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `latitude` and `longitude`     | Coordinates for the center of the weather grid cell used. They may differ slightly from the requested coordinates. |
| `current.time`                 | The date and time associated with the current data.                                                                |
| `current.interval`             | The interval, in seconds, used to calculate backward-looking sums or averages.                                     |
| `current.temperature_2m`       | Air temperature at 2 meters above ground. The value uses the unit selected by `current_units.temperature_2m`.      |
| `current_units.temperature_2m` | The unit used for `current.temperature_2m`, such as `°F`.                                                          |

The actual response includes other fields. The exact time and temperature change with the request and location.
