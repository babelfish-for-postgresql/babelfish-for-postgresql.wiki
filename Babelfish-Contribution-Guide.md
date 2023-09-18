# Table of Contents
- [Ways to Contribute](#ways-to-contribute)
- [Before Code Contribution](#before-code-contribution)
- [Basic Development Workflow](#basic-development-workflow)
  - [Building and Testing Babelfish](#building-testing-babelfish)
  - [How to Run Unit Tests](#how-to-run-unit-tests)
  - [Other Testing frameworks](#other-testing-frameworks)
  - [Continuous Integration](#continuous-integration)
- [Code of Conduct](#code-of-conduct)

# Ways to Contribute
Other than contributing code changes, there're lots of other ways to contribute to the Babelfish for PostgreSQL community. For example:

* Answer questions on [GitHub issues](https://github.com/babelfish-for-postgresql/babelfish_extensions/issues), [stackoverflow](https://stackoverflow.com/questions/tagged/babelfish)
* Report issue with detailed information, if possible attache a test with that;
* Investigate and fix an issue; We would appreciate if you could help to reproduce the issue, which is typically the hardest part. If you're looking for an open issue to work on, here is the list of [open issues](https://github.com/babelfish-for-postgresql/babelfish_extensions/issues);
* Review and test a PR. We have some PRs pending review, your reviewing or test can reduce the reviewing load on us;
* Submit new feature request or implementation. We welcome any feature suggestions, for new feature implementation, please create an issue with the design proposal first. It can help to get more engagement and discussion before reviewing your implementation;

# Before Code Contribution

We respect intellectual property rights of others and we want to make sure all incoming contributions are correctly attributed and licensed. A Developer Certificate of Origin (DCO) is a lightweight mechanism to do that.

Before contributing to the Babelfish projects, please make sure that you are able to sign the DCO. Your change will not be merged unless you have proper DCO signed. See the details of the [Developer Certificate of Origin](https://github.com/babelfish-for-postgresql/babelfish_extensions/blob/BABEL_3_X_DEV/CONTRIBUTING.md#developer-certificate-of-origin).

# Basic Development Workflow

## Building and Testing Babelfish
Since Babelfish is a set of extensions and dependencies that are integrated with the PostgreSQL eco-system, the build mechanisms follow how PostgreSQL is built and installed.

For more details, refer to [Building Babelfish](https://github.com/babelfish-for-postgresql/babelfish_extensions/blob/BABEL_3_X_DEV/contrib/README.md).

## How to Run Unit Tests

We use a home-grown test framework based on JDBC to execute a large number of unit tests which uses the JDBC Driver for SQL Server for database connectivity and allows you to perform end-to-end testing (i.e. testing of the T-SQL syntax and TDS protocol implementation) of Babelfish without the need to write any application level testing code.

Please refer to the [README.md](https://github.com/babelfish-for-postgresql/babelfish_extensions/tree/BABEL_3_X_DEV/test/JDBC/README.md) for details on how to use the JDBC test framework.

## Other Testing frameworks
We also have other testing frameworks that are used to test Babelfish functionality from different client drivers.
* [DotNet](https://github.com/babelfish-for-postgresql/babelfish_extensions/blob/BABEL_3_X_DEV/test/dotnet/ReadMe.txt)
* [ODBC](https://github.com/babelfish-for-postgresql/babelfish_extensions/blob/BABEL_3_X_DEV/test/odbc/README.md)
* [Python](https://github.com/babelfish-for-postgresql/babelfish_extensions/tree/BABEL_3_X_DEV/test/python)

## Continuous Integration

# Code of Conduct

This project has adopted the [Amazon Open Source Code of Conduct](https://aws.github.io/code-of-conduct). 

For more information see the [Code of Conduct FAQ](https://aws.github.io/code-of-conduct-faq) or contact `opensource-codeofconduct@amazon.com` with any additional questions or comments.