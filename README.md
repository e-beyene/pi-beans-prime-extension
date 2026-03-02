# pi-beans-prime-extension

Pi extension that injects `beans prime` output into the system prompt.

If `beans` CLI exists and a `.beans.yml` is found in the current project (or parent dirs), the extension runs `beans prime` on session start and adds that context before each agent run.

If not configured, it silently skips.

## Install

```bash
git clone git@github.com:e-beyene/pi-beans-prime-extension.git
mkdir -p ~/.pi/agent/extensions/beans-prime
cp pi-beans-prime-extension/index.ts ~/.pi/agent/extensions/beans-prime/index.ts
```

Start Pi and run:

```text
/reload
```

## Commands

- `/beans-refresh` — re-run `beans prime`
- `/beans-status` — show whether beans prime context is active
