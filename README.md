<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-maersk"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Maersk Scraper for Python. Schedules and container tracking." width="100%">
  </picture></a>
</p>

# Maersk Scraper for Python

Use `scrape_schedule_search` to compare sailings between locations or `scrape_tracking` for a shipment you already have.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-maersk) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/maersk-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [maersk.py](maersk.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_schedule_search` | `from_location`, `to_location`, `from_rkst_code`, `to_rkst_code`, `departure_date` | None |
| `scrape_tracking` | `tracking_number` | None |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_schedule_search '{"from_location": "FROM_LOCATION", "to_location": "TO_LOCATION", "from_rkst_code": "FROM_RKST_CODE", "to_rkst_code": "TO_RKST_CODE", "departure_date": "DEPARTURE_DATE"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_schedule_search`

```json
{
  "type": "object",
  "properties": {
    "url": {"type": "string"},
    "from_rkst_code": {"type": "string"},
    "to_rkst_code": {"type": "string"},
    "departure_date": {"type": "string"},
    "route_count": {"type": "integer"},
    "routes": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "route_id": {"type": "string"},
          "route_code": {"type": "string"},
          "route_direction": {"type": "string"},
          "estimated_transit_time": {"type": "string"},
          "estimated_transit_days": {"type": ["integer", "null"]},
          "vessel_name": {"type": ["string", "null"]},
          "origin_facility": {"type": ["string", "null"]},
          "destination_facility": {"type": ["string", "null"]},
          "departure_time": {"type": ["string", "null"]},
          "arrival_time": {"type": ["string", "null"]},
          "service_name": {"type": ["string", "null"]},
          "voyage_number": {"type": ["string", "null"]},
          "legs": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "carriage_type": {"type": "string"},
                "transport_mode": {"type": "string"},
                "vessel": {"type": ["object", "null"]},
                "origin": {"type": "object"},
                "destination": {"type": "object"},
                "transit_time": {"type": ["string", "null"]}
              }
            }
          }
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_tracking</code> · tracking_number, origin, destination, containers</summary>

```json
{
  "type": "object",
  "properties": {
    "tracking_number": {"type": "string"},
    "origin": {"type": ["string", "null"]},
    "destination": {"type": ["string", "null"]},
    "containers": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "container_number": {"type": ["string", "null"]},
          "container_type": {"type": ["string", "null"]},
          "last_updated": {"type": ["string", "null"]},
          "status": {"type": ["string", "null"]},
          "current_location": {"type": ["string", "null"]},
          "status_date": {"type": ["string", "null"]},
          "events": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "location": {"type": ["string", "null"]},
                "facility": {"type": ["string", "null"]},
                "description": {"type": "string"},
                "date": {"type": ["string", "null"]},
                "vessel": {"type": ["string", "null"]},
                "voyage": {"type": ["string", "null"]},
                "is_current": {"type": "boolean"}
              }
            }
          }
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/maersk-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
