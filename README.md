# XEE

Demo project to test XEE prevention API in Java Xerces.

[![Maven](https://github.com/thomasleplus/xee/actions/workflows/maven.yml/badge.svg?branch=main)](https://github.com/thomasleplus/xee/actions?query=workflow:"Maven"+branch:main)

The `external-general-entities = false` feature is accepted but not
blocking entity loading in the Xerces `ValidatorImpl`. We need to use
`setResourceResolver()` to intercept and neutralize external entity
requests instead.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code
of conduct and the process for submitting pull requests.

## Security

Please read [SECURITY.md](SECURITY.md) for details on our security
policy and how to report security vulnerabilities.

## Code of Conduct

Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for details on
our code of conduct.

## License

This project is licensed under the terms of the [LICENSE](LICENSE)
file.
