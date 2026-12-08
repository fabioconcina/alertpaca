## Security fix

- **serde_json updated to 1.0.157.** Older versions could overflow the
  stack while parsing deeply nested JSON (RUSTSEC-2026-0649,
  RUSTSEC-2026-0650). alertpaca parses JSON from the Syncthing REST API,
  the Docker socket, container registry token responses, restic snapshot
  output and MCP requests on stdin, so a crafted response from any of
  those could crash a run. Recommended for everyone.
