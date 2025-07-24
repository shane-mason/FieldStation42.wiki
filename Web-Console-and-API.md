# 🖥️ FieldStation42 Web Console & API Reference

This guide covers the JSON API endpoints provided by the FieldStation42 server (`fs42_server.py`). All endpoints return JSON. Example URLs assume the server is running at `http://localhost:4242`.

---

## 🛠️ Server Configuration

Set host/port in `main_config.json`:
```json
"server_host": "0.0.0.0",
"server_port": 4242
```

Start the server for build-time usage:
```sh
python3 station_42.py --server
```
Then visit [http://localhost:4242](http://localhost:4242) in your browser.

---

## 📦 Buildtime Endpoints

### Console: Root
- **GET /** — Returns the main web UI (`index.html`)

### API: Station Summary
- **GET /summary/** — Returns a summary of all stations (catalog & schedule info)
- **GET /summary/stations** — List all station network names
- **GET /summary/schedules** — Schedule summaries for all stations
- **GET /summary/schedules/{network_name}** — Schedule summary for a specific station
- **GET /summary/catalogs** — Catalog entry counts for all stations

### API: Station Config
- **GET /stations/{network_name}** — Config for a specific station

### API: Catalog Entries
- **GET /catalogs/{network_name}** — All catalog entries for a station
- **GET /catalogs/search/{network_name}?query=foo** — Search catalog entries by query string

### API: Schedule Blocks
- **GET /schedules/{network_name}?start=YYYY-MM-DDTHH:MM:SS&end=YYYY-MM-DDTHH:MM:SS** — Schedule blocks for a station, optionally filtered by start/end

---

## 🕹️ Playtime Endpoints (Planned)

- OSD Display Text: Show text on OSD (with optional audio)
- Play Status: Same as `play_status.socket`
- Channel Command: Same as `channel.socket`, but via web API
- Volume Command: Change system volume
- Halt Command: Safely halt the system
- Shutdown FS42: Close all FS42 apps, leave device powered on

---

## 📝 Example Responses

**Station Summary:**
```json
{
  "summary_data": [
    {
      "network_name": "PublicDomain",
      "catalog_summary": { "entry_count": 42, "total_duration": 12345.67 },
      "schedule_summary": { "network_name": "PublicDomain", "start": "2025-07-13T00:00:00", "end": "2025-07-14T00:00:00" }
    }
  ]
}
```

**Station List:**
```json
{ "network_names": ["PublicDomain", "PBS"] }
```

**Schedule Summary:**
```json
{ "schedule_summary": { "network_name": "PublicDomain", "start": "2025-07-13T00:00:00", "end": "2025-07-14T00:00:00" } }
```

**Catalog Entries:**
```json
{ "network_name": "PublicDomain", "catalog_entries": [ { "path": "catalog/public_domain/quickstop/Designfo1956_512kb.mp4", "title": "Designfo1956_512kb", "duration": 556.79 } ] }
```

**Schedule Blocks:**
```json
{
  "network_name": "PublicDomain",
  "schedule_blocks": [
    {
      "content": [ { "path": "catalog/public_domain/quickstop/Designfo1956_512kb.mp4", "title": "Designfo1956_512kb", "duration": 556.79 } ],
      "start_time": "2025-07-13T00:00:00",
      "end_time": "2025-07-13T00:30:00",
      "title": "quickstop",
      "plan": [ { "path": "catalog/public_domain/quickstop/Designfo1956_512kb.mp4", "skip": 0, "duration": 556.79 } ],
      "break_strategy": "standard",
      "break_info": { "start_bump": null, "end_bump": null, "bump_dir": "bump", "commercial_dir": "commercial" }
    }
  ]
}
```

---

## ℹ️ Notes
- All endpoints return JSON
- Date/time parameters: ISO format (`YYYY-MM-DDTHH:MM:SS`)
- Catalog/schedule data may be nested objects/lists
- See `fs42_server.py` for more details

---

## 🏗️ Coming Soon
- (Re)Build Catalog, Schedule, Sequences, Breakpoints via API
- OSD & WebRemote will be exposed under this API
