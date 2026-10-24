# Todos — host-max-sessions-config

Expose `SHAREGRID_MAX_SESSIONS` in the host launch scripts so users can easily
run with multiple concurrent session slots (eliminating "slot busy" rejections
when OpenCode makes concurrent connection attempts).

- [x] Add `SHAREGRID_MAX_SESSIONS` to `docker-run.sh` (pass to container with `-e`)
- [x] Add `SHAREGRID_MAX_SESSIONS` to `macos-run.sh` (export it)
- [x] Add `SHAREGRID_MAX_SESSIONS` interactive prompt to `run-host.sh`
- [x] Update script header comments to document the new env var
- [x] Test the changes
- [x] Commit
