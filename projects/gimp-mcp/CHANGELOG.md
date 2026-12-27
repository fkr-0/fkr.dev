# Changelog

All notable user-facing changes to **gimp-mcp-pro** are recorded here. Until a
new version is tagged, entries remain in **Unreleased**.

## Unreleased

### Added

- Streamable HTTP and SSE server transports with explicit loopback host/port
  options; stdio remains the default for existing MCP clients.
- GIMP **Tools → MCP Server** menu entries to start and stop the resident TCP
  bridge and open a GTK status/log window. The window also observes the
  separately supervised HTTP process and companion log where available.
- Automated coverage for the menu's persistent-extension registration, socket
  shutdown, bitmap geometry, and export-result handling.

### Fixed

- Avoided duplicate TCP server instances by keeping GIMP plug-in discovery
  side-effect-free and registering a single resident extension.
- Closed accepted client sockets when the bridge is stopped, allowing clean
  stop/start cycles without stranded connections.
- Corrected bitmap crop coordinates for both `x`/`y` and legacy `origin_x`/
  `origin_y`, validated crop bounds and scaling dimensions, and detected failed
  or invalid PNG exports.

### Notes

- GIMP menu Start/Stop controls **only the GIMP TCP bridge**. The separate MCP
  HTTP server is managed by the launcher or a standalone server process.
- The in-GIMP menu entries are image-scoped and require an open document.

## 0.3.0

- Existing typed async tools, repeatable flows, and native GIMP integration
  established before the current unreleased work.
