# OLaunch packages

The signed apt repository served at https://packages.olaunch.io.

It holds the OLaunch server agent `.deb` packages. CI publishes them; nothing here is edited by hand.

## olaunch-devbox

`olaunch-devbox` has its own repository under `/devbox` (https://packages.olaunch.io/devbox, suites bookworm,
trixie, jammy and noble, component `main`), signed with its own key, `devbox/olaunch-devbox-archive.gpg` (binary keyring, the one hosts install; `.asc` is the same key armored)
(ed25519, fingerprint 21683A35405388886E582C9BB1619024EC6DD83F). The root suites never index `devbox/pool`,
and the devbox suites never index the root `pool`, so neither key signs the other's packages.
