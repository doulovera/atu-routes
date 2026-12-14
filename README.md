# atu-routes

Unofficial Metropolitano route data for Lima. All lookups use static JSON.

## Start here

Give the agent access to the repository and point it at [routing.json](routing.json). For example, “Usa routing.json para responder mis preguntas sobre el Metropolitano. Estoy en la estación Izaguirre y voy a Javier Prado.”

The agent uses its clock in Lima time. If you only say “Estoy en la estación Izaguirre”, it asks “¿A qué estación vas?” The [Izaguirre file](stations/izaguirre.json) lists services you can board, their destinations, operating hours and remaining stops in travel order.

- Each file under `stations/` uses IDs without the `metropolitano-` prefix. The digits in `12345 05:30-10:00` mean Monday through Friday. A trailing `+1` means the window ends the next day.
- For a transfer, match a downstream stop to a stop before your destination on an arriving direction. Check both schedules. Platforms, walking times and connections are unverified.
- A direction marked `endpointsOnly` can have intermediate stops. Never count it as a single hop.

## Coverage

The [July 25, 2026 snapshot](https://github.com/doulovera/atu-cli/tree/ed3363f/data) has selective updates from [ATU](https://portal.atu.gob.pe/QR/) dated December 14, 2026. The data covers 45 services and 111 stop records. Of 89 directions, 85 have published hours. The station files omit four unverified reverse directions. Belaunde, Milagros de Jesús and Puno lack a named outer terminal. Of the scheduled directions, 42 list only endpoints.

There are no live arrivals, travel times, frequencies or holiday overrides. The 36 approximate station coordinates come from a [third-party Lima map](https://services4.arcgis.com/8KnFyBLU79Ab2ByM/arcgis/rest/services/Mapa_de_transporte_en_Lima_WFL1/FeatureServer/3). They cannot establish the nearest station across the full network.

## Maintaining the data

[Services](data/services.json) and [stops](data/stops.json) are the source of truth. Each direction lists ordered stop IDs and its own hours. Supplement links document individual corrections. [Metadata](data/metadata.json) records sources and limitations. [Lines](data/lines.json) and [systems](data/systems.json) describe the network.

Update affected station files alongside any route or schedule change. For every scheduled direction, each stop except the last must list the remaining stops under `board`. Every stop except the first must include the direction in `arrivingDirectionIds`. Keep stop-specific time restrictions with the affected entries.

The former `metropolitano-aramburu` record and its duplicate Súper Expreso direction are consolidated under `metropolitano-comunidad-andina-aramburu`. Feeder stops with the same name as a trunk station have separate IDs where identified.
