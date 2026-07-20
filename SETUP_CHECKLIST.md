# Meta Ray-Ban Display Web Apps setup checklist

## Repository and hosting audit

- The repository currently contains no application or hosting configuration (only
  the Git metadata and `.gitkeep`).
- No hosting provider, public URL, deployment command, or local development
  command is defined yet.
- No application code should be added until the hardware and account checks below
  pass and an HTTPS hosting plan is chosen.

## Documentation lookup status

The requested Wearables MCP endpoint could not be reached from this environment:
its connection was rejected with HTTP 403 before `search_webapps_docs` could be
listed or called. The linked setup page also could not be retrieved by the
available web client (HTTP 401). Consequently, the exact current minimum Meta AI
app version cannot be responsibly copied into this checklist. Confirm that value
on the official [Web Apps setup guide](https://wearables.developer.meta.com/docs/develop/webapps/setup/)
before testing; do not substitute a guessed version.

## Smallest pre-code checklist

- [ ] **Hardware:** Pair the supported Meta Ray-Ban Display glasses (and their
  required companion hardware, if the official guide lists it) to the phone that
  will be used for testing; confirm the glasses are connected and fully updated.
- [ ] **Meta AI app:** Install at least the exact minimum Meta AI app version shown
  in the current official setup guide. Record the installed version here:
  `____________`.
- [ ] **Developer Mode:** Enable Developer Mode for the paired glasses in the Meta
  AI app, following the current setup guide, and confirm it remains enabled after
  reconnecting the glasses.
- [ ] **HTTPS hosting:** Choose a host that provides a publicly reachable HTTPS
  URL with a valid certificate (not an HTTP-only LAN address). Record the provider
  and intended URL here: `____________` / `https://____________`.
- [ ] **Local browser verification:** Before opening the URL on the glasses, serve
  the eventual app locally and verify it in a desktop/mobile browser with no
  console errors, failed network requests, mixed content, or certificate errors;
  then repeat against the deployed HTTPS URL.

Once these five items are resolved, add only the minimal static web application
and deployment configuration required by the selected host.
