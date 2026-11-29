# Eario catalog

The default catalog of the [Eario](https://github.com/rtonneau/eario) hub.
A hub reads `catalog.json` from this repository's default branch and lists its
dashboards under "Catalogs"; installing one needs no manual key check, because
this catalog vouches for the key.

## Dashboards

| Dashboard | Repository | Slug |
| --- | --- | --- |
| Data Explorer | `rtonneau/eario` | `data-explorer` |
| Signal Lab | `rtonneau/eario` | `signal-lab` |

Both are signed with the Eario release key:

```text
untrusted comment: minisign public key 9628EB63EE8BC0B8
RWS4wIvuY+soll04lyz2VYCwGEzVc3U6a4quGzrG08wm5kEuVcqspklH
```

## Getting listed

Open a pull request that adds an entry to `catalog.json` with your
repository, your slug if the repository publishes several dashboards, and the
key line (the second line) of your `minisign.pub`. The format and the rules a
hub applies are in
[Publishing a dashboard](https://github.com/rtonneau/eario/blob/main/docs/development/publishing-a-dashboard.md#getting-listed-in-a-catalog).
