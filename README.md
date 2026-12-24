# usgs-earthquakes-rs

Count earthquakes near any point, and find the strongest or latest one, from Rust with no API key.

![An earthquake decoded from an invented response](docs/showcase/showcase.png)

*Real output on invented sample data; more in [docs/showcase.md](docs/showcase.md).*

Blocking client for the [USGS Earthquake Catalog](https://earthquake.usgs.gov/fdsnws/event/1/) FDSN event API. It queries the live API and persists nothing.

## Install

```toml
[dependencies]
usgs-earthquakes = { git = "https://github.com/davidawad/usgs-earthquakes-rs", tag = "v0.1.0" }
```

## Usage

```rust
use usgs_earthquakes::{Area, Client, Order, Query};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let query = Query {
        area: Area::Radius { lat: 34.05, lon: -118.24, km: 100.0 },
        start: "2016-11-23".into(),
        min_magnitude: Some(3.0),
    };
    let client = Client::new();
    let (count, _url) = client.count(&query, "2026-11-23")?;
    let (strongest, _url) = client.top_event(&query, "2026-11-23", Order::Magnitude)?;
    println!("{count} events; strongest {strongest:?}");
    Ok(())
}
```

`Area::Radius` and `Area::Bbox` map to the API's circle and rectangle filters. Transient transport failures and HTTP 429/5xx are retried three times.

## Terms

| Source | Automated access | Redistribution and attribution | Rate limits |
|---|---|---|---|
| [USGS Earthquake Catalog](https://earthquake.usgs.gov/fdsnws/event/1/) | Public keyless REST API; intended for programmatic use. | U.S. Government work, public domain; credit USGS. | Queries returning over 20,000 events are rejected (`count` has no such limit); no numeric request limit stated. |

## Related crates

[`dizhen`](https://crates.io/crates/dizhen) lists the latest earthquakes from the USGS and from China's CENC; its last release was in March 2023. This crate searches the USGS catalog by place, date and magnitude. Checked on crates.io 2026-12-24.

## License

GPL-3.0-or-later; see [LICENSE](LICENSE). Unofficial client, not affiliated with or endorsed by the US Geological Survey.
