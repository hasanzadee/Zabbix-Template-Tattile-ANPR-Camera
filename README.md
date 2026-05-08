# Zabbix Template — Tattile ANPR Camera

Comprehensive Zabbix 7.4 template for **Tattile ANPR / LPR cameras**
(Vega Smart family). Combines three data sources:

* **SNMP v2c** — system metrics (CPU, memory, storage, temperature,
  humidity, supply voltage, NTP, network interfaces, disk I/O).
* **REST API** — license / permit status, recognition statistics,
  service health (HTTP Basic auth via macros).
* **Log scraping** — counts of WARN / ERROR lines per minute pulled
  from the camera's recent log file.

| Metric            | Value |
|-------------------|------:|
| Items             |   110 |
| Triggers          |    51 |
| Zabbix version    |   7.4 |

---




## Import

1. **Configuration → Templates → Import** in the Zabbix UI.
2. Select `zabbix_template_tattile.yaml`.
3. Create a host with an **SNMPv2 interface** on port 161 reachable
   over IP / DNS.
4. Link the **`Tattile ANPR Camera`** template to the host.
5. Set host-level macros (see below) — at minimum the web credentials.

---

## Macros

| Macro                       | Default     | Notes                                 |
|-----------------------------|-------------|---------------------------------------|
| `{$SNMP_COMMUNITY}`         | `tattile`   | Vendor default community              |
| `{$TATTILE.WEB.SCHEME}`     | `http`      | Set to `https` if TLS is enabled      |
| `{$TATTILE.WEB.USER}`       | _empty_     | **Set on host** — REST API user       |
| `{$TATTILE.WEB.PASS}`       | _empty_     | **Set on host**, secret macro         |
| `{$TATTILE.TEMP.HIGH}`      | `70`        | °C                                    |
| `{$TATTILE.TEMP.LOW}`       | `-10`       | °C                                    |
| `{$TATTILE.HUM.HIGH}`       | `90`        | %                                     |
| `{$TATTILE.VOLT.HIGH}`      | `26`        | V (24 V system)                       |
| `{$TATTILE.VOLT.LOW}`       | `11`        | V                                     |
| `{$TATTILE.CPU.HIGH}`       | `90`        | %                                     |
| `{$TATTILE.MEM.HIGH}`       | `90`        | %                                     |
| `{$TATTILE.STORAGE.HIGH}`   | `90`        | %                                     |

---

## Triggers — selected highlights

* Camera unreachable (ICMP / SNMP / REST)
* High temperature, low / high supply voltage, high humidity
* High CPU / memory / storage usage
* NTP not synchronized
* Recognition count dropped to zero (camera-blind detection)
* Configuration drift (license, schema, IP, time zone changed)
* Spike of `ERROR` lines in the camera log

All thresholds use proper hysteresis (recovery threshold differs from
the firing threshold).

---



## Compatibility

* Zabbix **7.4** (export `version: '7.4'`).
* SNMP polling uses `SNMP_AGENT` items (no traps required).
* REST monitoring requires Zabbix server / proxy to have outbound HTTP
  access to the camera.

## License

MIT.
