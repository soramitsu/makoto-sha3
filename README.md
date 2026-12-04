# SHA-3, Keccak and SHAKE

SHA3-224/256/384/512, Keccak-256 and streaming SHAKE128/256. Use `update_range` to absorb a field in a larger buffer. It returns false and preserves the sponge when the supplied range is invalid.

## Modules

- [sha3](src/sha3.spec.mkt) · [implementation](src/sha3.mkt)

## Use with Kamotsu

This [Makoto](https://github.com/soramitsu/makoto) source library uses the package name `sha3`. With a matching Kamotsu toolchain on your path, run these commands from a directory for sibling checkouts.

```sh
git clone https://github.com/soramitsu/makoto-keccak.git keccak
git clone https://github.com/soramitsu/makoto-sha3.git sha3
kamotsu --package sha3 check
kamotsu --package sha3 test
```

A sibling application can import the package from its `Kamotsu.toml`.

```toml
[dependencies]
sha3 = { path = "../sha3" }
```

## License

[Apache License 2.0](LICENSE).
