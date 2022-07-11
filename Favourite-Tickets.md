## Unsorted

* [#8186: New constraint form `all installed`](https://github.com/haskell/cabal/issues/8186)
  - [Docs on `installed`](https://cabal.readthedocs.io/en/latest/setup-commands.html?highlight=installed#cmdoption-runhaskell-Setup.hs-configure-constraint) (very sparse)

* [#5901: cabal new-build doesn't produce logs for local packages](https://github.com/haskell/cabal/issues/5901)

* [#2146: allow "upload" to local repository](https://github.com/haskell/cabal/issues/2146)

## UI/UX

* [#7462: Feature request: enable --enable-documentation by default](https://github.com/haskell/cabal/issues/7462)

* [#6732: foo,bar} /= {foo, bar}, parse of field 'packages' failed](https://github.com/haskell/cabal/issues/6732)

* [#7993: Dependency resolution errors due to non-upgradeable packages should refer to compiler version][t7993]

* [#7813: Misspelled user-flags (-f) are silently ignored][t7813]

* [#8003: prefix the name of the component before all output lines from building that component](https://github.com/haskell/cabal/issues/8003)

* [#5079: new-test should imply --enable-tests](https://github.com/haskell/cabal/issues/5079)

## "Mostly done" but abandoned

* [PR 7396: Improve error message when multiple .cabal files are in the same directory ](https://github.com/haskell/cabal/pull/7396)
  - needs integration test (?)

* [#8093: Fix splitArgs function][pr8093]
  - need to adapt quickcheck test to not generate now-invalid strings with single quotes

* ~~[#7104: drop “>=“ in CabalSpecV1_18 in checkCabalVersion](https://github.com/haskell/cabal/pull/7104)~~

[t7993]: https://github.com/haskell/cabal/issues/7993
[pr8093]: https://github.com/haskell/cabal/pull/8093
[t7813]: https://github.com/haskell/cabal/issues/7813