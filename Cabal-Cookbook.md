
### Cabal check for outdated deps

- https://github.com/haskell/cabal/issues/1751#issuecomment-1037574800 (can be decided by `cabal outdated`)

### Cabal doctest 

- https://github.com/haskell/cabal/pull/7688

### Cabal upload docs (hackage upload docs)

- https://github.com/haskell/cabal/issues/8249 this should be copied from the hackage upload page to
  cabal documentation.

### Cabal "typecheck" (no-code variation)

- https://github.com/haskell/cabal/issues/1176#issuecomment-1179723437

### Cabal --offline not working

- [Can work around with `active-repositories](https://github.com/haskell/cabal/issues/5346#issuecomment-879876778)
  but with an unfortunate side effect of blocking all repositories, even local ones, which don't require network.