# Editing E-Ink Dashboard from Home Assistant MCP

This local build adds two administrator-only Home Assistant WebSocket commands to E-Ink Dashboard 0.10.0. It uses the installed HA-MCP server and its existing `ha_call_service` tool. No MCP source change, extra token or second server is needed.

## Installation and rollback

1. Back up the current Home Assistant configuration and the installed `custom_components/eink_dashboard` folder. This package is intended for version 0.10.0.
2. Extract the patched integration ZIP into `/config/custom_components/eink_dashboard/`. The ZIP has `manifest.json` at its root. Keep the existing config entry and its storage.
3. Restart Home Assistant. Use `ha_list_services` with `catalog="ws_commands"` and `query="eink_dashboard"` to confirm that both new commands appear. The HA-MCP connection must be an administrator and allow WebSocket calls.
4. To roll back, restore the original folder or redownload the official release in HACS, then restart. HACS upgrades can overwrite these additions. Restoring code alone does not revert layout edits.

## Agent workflow

Use `ha_get_integration(domain="eink_dashboard")` to find the config entry. The entry ID differs from the image entity ID and the OpenDisplay device ID. Pass the JSON examples below to `ha_call_service` as arguments. Supply the current best-practices acknowledgment separately if required by the server.

1. Read the dashboard. Keep a copy of the complete original widget array for rollback.

```json
{"ws_command":"eink_dashboard/get_layout","data":{"entry_id":"ENTRY_ID"}}
```

The result contains `widgets`, `revision`, `display`, `device`, `widget_types` and `max_widgets`. Coordinates use pixels. Preserve unrelated widgets, nested options and drawing order. The revision covers the widget array only. Check display dimensions again if the device settings change.

2. Render a proposed nonempty widget list without saving. The existing command returns one SVG per widget. An empty preview list renders the saved layout.

```json
{"ws_command":"eink_dashboard/render_widgets","data":{"entry_id":"ENTRY_ID","widgets":[{"type":"heading","text":"Today","x":32,"y":32}]}}
```

3. Save the **entire** desired array. The example below replaces everything with one heading. An empty array clears the display layout. Use the actual revision from step 1.

```json
{"ws_command":"eink_dashboard/set_layout","data":{"entry_id":"ENTRY_ID","expected_revision":"REVISION","widgets":[{"type":"heading","text":"Today","x":32,"y":32}]}}
```

The command shares the editor's structural checks, persistence and image refresh. It returns `revision` and `count`. It does not validate every widget-specific field or directly upload to OpenDisplay. Existing delivery automations can send the new image. On conflict, re-read and reconcile edits. On a timeout or refresh error, read before retrying because storage may already have changed.

4. Verify with another read. To undo, submit the original array with the current revision after checking for intervening edits. Reload any browser editors left open before saving from them. The existing browser POST is unconditional.

The image endpoint has the original integration's access rules. Keep sensitive content out of dashboards whose PNG URL is reachable by others.
