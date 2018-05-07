
1. Use `package.json` property (e.g., validate with `fixpack`)
1. Specify exact versions

    > ```shell
    > npm config set save-exact=true
    > npm config set save-prefix=
    > npm config set save=true
    > ```

1. Use shrinkwrap
1. _Never_ install globally, even if a README says to

    > ```shell
    > ⛔️  Never install libraries globally
    > npm install -g anything
    > ```

1. No system-level subprocesses

    1. docker containers can help with this
    1. This is highly dubious in the long term and espouses the "Inner Platform Effect" antipattern
    1. the HTTP implementation in `cURL` is almost certainly far superior to the one in `$YOUR_RUNTIME`

