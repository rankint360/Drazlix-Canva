# Original Sites source history

`sites-source.bundle` is a complete Git bundle of the seven source commits through `4ca295d2c41dcd36c148bada52f55f56c364b6a3`, before GitHub handoff documentation was added. `git bundle verify` passed. It contains the application source, assets, notes and original commit identities/history, but no temporary repository credentials or browser uploads.

GitHub was initialized through the authenticated connector because native Git could not use the Windows credential store in the session sandbox. The new GitHub import history and the original Sites history are therefore distinct; the original is retained here rather than rewritten or claimed to be the GitHub branch ancestry.

Inspect independently:

```sh
git bundle verify history/sites-source.bundle
git clone history/sites-source.bundle ../drazlix-sites-history
```

Continue development in the canonical GitHub checkout, not the historical clone. Future sessions should push normal fast-forward commits when native credentials work, or use the connected GitHub Git-data API with an expected branch head and verify the resulting tree and branch SHA. Do not force-push either history.
