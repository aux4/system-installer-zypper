# aux4/system-installer-zypper

## command registration

### exposes zypper and linux aliases

```execute
aux4 aux4 pkger system --help
```

```expect:partial
zypper
```

## package operation contract

The installer uses non-interactive zypper operations and does not enable recommended packages implicitly.
