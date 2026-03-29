This is a fork of the [byteorder-lite](https://crates.io/crates/byteorder-lite) crate. The git repository is located at https://github.com/image-rs/byteorder-lite.

# ai_byteorder_lite

[![crates.io](https://img.shields.io/crates/v/ai_byteorder_lite.svg)](https://crates.io/crates/ai_byteorder_lite)
[![Documentation](https://docs.rs/ai_byteorder_lite/badge.svg)](https://docs.rs/ai_byteorder_lite)
[![Build Status](https://github.com/atom-planet-embrace/ai-byteorder-lite/workflows/ci/badge.svg)](https://github.com/atom-planet-embrace/ai-byteorder-lite/actions)

This crate is a fork of the `byteorder` crate which sets
`#![forbid(unsafe_code)]`. It includes all traits and most methods from the
original crate, but the `ReadBytesExt::read_*_into` family of methods had to be
removed because they currently cannot be implemented without unsafe code.

`byteorder-lite` is not affiliated with the main `byteorder` crate.
