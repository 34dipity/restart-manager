# Restart-manager

Find and restart Windows processes locking files from Rust.

## Installation

```sh
cargo add restart-manager
```

## Usage

```rust
use restart_manager::RestartSession;

fn main() -> Result<(), restart_manager::Error> {
    let mut session = RestartSession::new()?;
    session.register_files(["Cargo.toml"])?;
    let applications = session.affected_applications()?;
    println!("Affected applications: {}", applications.len());
    session.end()
}
```

## Documentation

[Read the documentation](docs/README.md).

## Contact

Report bugs and request features in [GitHub Issues](https://github.com/34dipity/restart-manager/issues).
For general questions, private inquiries, or questions about more than one project, email [hi@yasunobu.dev](mailto:hi@yasunobu.dev).
Follow the [security policy](https://github.com/34dipity/restart-manager/blob/main/SECURITY.md) to report a vulnerability.

## License

Licensed under either of the [Apache License, Version 2.0](LICENSE-APACHE) or the [Massachusetts Institute of Technology (MIT) license](LICENSE-MIT), at your option.
You license each contribution you submit under the same two licenses, without other terms, unless you state otherwise.
