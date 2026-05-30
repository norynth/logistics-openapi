# Norynth Logistics OpenAPI 3.0 Specification

```bash
openapi-generator generate -i logistics.yaml -g php -o ./client-php
```

## Endpoints

- `GET /v1/fleet/vehicles` — List vehicles
- `GET /v1/tracking` — Track a shipment
- `POST /v1/routeiq/optimise` — Route optimisation
- `GET /v1/carrier/rates` — Rate requests

## Documentation

Full API reference: https://logistics.norynth.com/docs

## License

MIT
