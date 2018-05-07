<blockquote>
  <h2>Explicitly declare and isolate dependencies</h2>
</blockquote>

<q cite="https://12factor.net/dependencies">**A twelve-factor app never relies on implicit existence of system-wide packages. It declares all dependencies, completely and exactly, via a dependency declaration manifest.** Furthermore, it uses a dependency isolation tool during execution to ensure that no implicit dependencies 'leak in' from the surrounding system. The full and explicit dependency specification is applied uniformly to both production and development.</q>

## Node.js dependencies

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

