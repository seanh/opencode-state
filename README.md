Docker Sandboxes OpenCode State Mixin
=====================================

A Docker Sandboxes mixin kit that keeps your OpenCode state (recently used
models, prompt history, attached files, prompt stash, TUI state, OpenCode
server password, etc) in a Docker Sandboxes volume, so it survives removing
(not just stopping) the sandbox and comes back when you create a new sandbox
with the same name.

Usage
-----

```console
sbx run sbx/opencode:latest --kit snhmnd/opencode-state:latest
```

Persisting session history and config
-------------------------------------

If you also want to persist your OpenCode session history, use [opencode-sessions](https://hub.docker.com/r/sbx/opencode-sessions).

If you also want to persist your OpenCode config, use [opencode-config](https://github.com/seanh/opencode-config).

All three mixins can be used together:

```console
sbx run sbx/opencode:latest --kit sbx/opencode-sessions --kit snhmnd/opencode-config:latest --kit snhmnd/opencode-state:latest
```

Security
--------

The kept state is stored in a volume that belongs to the sandbox's name. Docker
Sandboxes keeps the volume after the sandbox is removed and reuses it if you
create a new sandbox with the same name. Sandboxes with other names can't see
it.

To delete the kept state, remove the sandbox and then its state volume (replace
`my-sandbox` with your sandbox's name):

```console
sbx rm my-sandbox
sbx volume rm $(sbx volume ls --sandbox my-sandbox --json | jq -r '.[] | select(.path == "/home/agent/.local/state/opencode") | .name')
```
