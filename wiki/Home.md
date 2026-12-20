# SigmaOS-arena-chess

SigmaOS integration for GNU Chess: package management, config deployment, and CLI helpers.

## Commands

```bash
sigmaos-arena-chess install   # install package + deploy defaults
sigmaos-arena-chess deploy    # copy config templates to $HOME
sigmaos-arena-chess status    # binary/package/config report
sigmaos-arena-chess reset     # remove deployed config
sigmaos-arena-chess open      # launch the application
```

## Design

- Shell-based component manager (Omarchy-style per-app repos)
- Secure defaults; no secrets stored
- Deterministic `test.sh` with isolated `$HOME`
