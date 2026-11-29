# Search

Three tabs for finding data. Viewer and above. Route prefixes: `/logs`, `/events`, `/live-events`.

| Tab | Sidebar name | In-page name | Data |
|---|---|---|---|
| Log search | Log search (`/logs`) | Logs | Raw messages from agents and syslog |
| Events | Events (`/events`) | Endpoint events | Decoded endpoint events |
| Live events | Live events (`/live-events`) | Live tail | Telemetry as it arrives |

## Log search and Events

Both use the same explorer.

- **Query bar.** Examples: `log_type:linux_auth AND raw_message:"Failed password"` for logs, and `event_action:login_failed AND user_name:root` for events.
- **Time range:** last 15 minutes, 1 hour, 4 hours, 24 hours, 7 days or 30 days. Clicking the histogram zooms in, and adds a removable "time" chip.
- **Add filter:** a builder with AND and OR groups. Operators: contains, equals, not equals, starts with, greater than, greater than or equal, less than, less than or equal, exists, does not exist.
- **Fields panel:** click a value to add `field:value` to the query.
- **Saved searches:** pick, delete, or save with a name. "Share with my team" makes it visible to the group.
- **Results table:** expand a row to:
  - filter on its IP, host or user;
  - view raw JSON (events only);
  - open the evidence view;
  - add it to a case (analyst and above).
- Page size 25, 50 or 100. Paging is by cursor.

## Live events

Route: `/live-events`.

- Range: 1 hour, 6 hours, 24 hours or 7 days.
- KPIs: stored documents, events in the range, unique source IPs.
- Charts: event volume, volume by log source, authentication failures, top source IPs, log sources, event actions, events per agent.
- **Newest events:** a live stream of up to 500 rows. You can pause, clear, choose columns and export CSV.

## Search from the command palette

Press Ctrl+K (Cmd+K on macOS) anywhere. From two characters, it also searches alerts and cases. Results show five of each.
