# Git Guild Technical Overview

The Git Guild is a team of engineers and designers working on open source projects. So far, we have built an authentication standard, a trustless application framework, and a number of example applications focused on digital currency market access.

By starting with the base of the application, our framework consistently choses a modular and peer to peer (p2p) structure. We believe that smaller, single purpose software tools have the most reusability value. Furthermore, we believe that the user experience should be paramount in any project. Users should be given control, and none of the user's information or valuables can be lost under any circumstances. This means peer to peer, and client side management of information and valuables, with the user ultimately in control.

Authentication needs to be done with asymetric cryptography, so no secrets are shared, and messages are provably authenticated by the user. Strong data typing with an ORM will facillitate any popular SQL database, as well as Swagger for API documentation and client development. Use Redis to send messages and cache data for processing or retransmission via http or websocket. Boom! You've got yourself a framework.

Not so fast. There are many small choices and details to work out for the above to work. Most of them are described in this document, but some are still open issues. If you find any problems with this document, please contact us, open a Pull Request, or an Issue.

## Project Organization

The Git Guild organizes itself and its projects on [github](http://github.com/gitguild). For those non-techy readers, git is a "version control" tool, and github is a popular git server host. Version control means that it tracks changes to documents over time. Git and github answer questions like:
  
 + Who made the changes?
 + What exactly was changed?
 + Which version of the document was changed?

Additionally, github provides related project management tools like Issues and Pull Requests. Issues are just what they sound like: a way to document some task or bug that needs to be worked on. Pull Requests are a bit more complicated. You can think of it as a request to make changes. You first specify exactly which changes you want to make to the documents, then you request that those changes be integrated.

In the Git Guild, sponsors pay our members to document and resolve Issues, make Pull Requests, and otherwise participate in the development process. This honor is only possible by maintaining the highest standards. In this section, we explore the standard Git Guild project repository.

### README

This document should give an overview of the project, including purpose, installation, usage, and organization. The main audience for this document is usually contributors to the project, so the contents are an introduction to would-be collaborators.

The README document and many others use the markdown format. This human writable and readable format is used extensively by the Git Guild, and we recommend practicing it hands on with perhaps a 15 minute introduction on their [site](http://daringfireball.net/projects/markdown/). This document is also written in markdown.

### Wikis

Each github project can have its own wiki, and we make heavy use of this. Though wikis can have many purposes, Git Guild software projects use wikis for storing roadmaps, and specifications (aka specs).

##### Home w/ Roadmap

The standard Git Guild software project should have a wiki Home which includes a project description and roadmap. After the README, this is the next place a new contributor should look for information about a project.

##### Requirements

A requirements document describes what the program is supposed to achieve. What can the user do with the program, from a high level? Don't worry about the how.

##### Functional Spec

A functional specification defines the behavior of the program, as seen from the outside. It should be exhaustive, testable, and eventually tested.

##### Design Spec

A design specification describes the internal operations of the program. How will the program achieve the functionality described in the functional spec? What sub-components and data models are used?

### Git Governance

Git Guild repositories are governed by voluntary charters and contracts. Contributors, maintainers, testers, reporters, and others who wish to collaborate on the project must agree to general working terms, including pay, roles, and responsibilities. To facillitate this, the Git Guild is developing a [toolset](http://github.com/gitguild/gitguild) that will make it easier for Guild members to manage their contracts, pay and other responsibilities. If a repository is under the management of a Guild, it will have a `.gg` directory with charter, contracts, and other governance documents inside.

## Trustless Application (TAPP) Framework

### Running Services

TAPPs that are runnable should include a Command Line Interface (CLI), and/or a daemonized process.

When a CLI is called for, it is strongly recommended to use Python's [Argparse](https://docs.python.org/2/library/argparse.html).

When daemonizing a process, a number of different choices are available. Recommended ones are: [supervisord](http://supervisord.org/), [gunicorn](http://gunicorn.org/), and [python-daemon](https://pypi.python.org/pypi/python-daemon/). Whatever is chosen, well behaved start and stop commands must be available and documented in the README.

### Configuration

Currently, most TAPPs are configured via an [ini file](https://en.wikipedia.org/wiki/INI_file), usually specified in an [environment variable](https://en.wikipedia.org/wiki/Environment_variable). The contents of this file and the name of the configuration variable should be specified in the project README.

Some TAPPs, like the soon-to-be-published [Trade Manager](https://github.com/deginner/trade-manager/wiki), have been moved to a database configuration system. This allows the app to be re-configured without restart, but the method is probably not safe for storage of sensitive information like private keys.

### Authentication

After months worth of research and experimentation, we decided to create a new authentication standard: [bitjws](http://github.com/deginner/bitjws). Bitjws is really a combination of two existing standards. It is JWS ([JSON Web Signature](http://self-issued.info/docs/draft-ietf-jose-json-web-signature.html)) using Bitcoin message signing as the algorithm.

As we're initially designing services for a digital currency environment, Bitcoin message signing carries a number of advantages. Users can store (or generate using PBKDF2) an extended private key, which allows them to generate a number of keys for both Bitcoin and/or bitjws use. This unified keyring method will let TAPPs into many existing bitcoin wallets and services with minimal cryptographic change.

![TODO Diagram of keyring]()

JSON Web Signatures is actually more obscure than Bitcoin. Still only a draft standard, we feel that it has the functionality we need to format and sign messages in a safe and secure manner. Our use of JWS is not typical, and their documentation refers to OpenID tokens, not our authentication standard.

![TODO breakdown of a bitjws message]()

Bitjws is in live production use by licensed financial services companies. It is a tried and tested method of authenticating API messages. As such, it has a number of libraries and packages available.

##### Core bitjws Libraries

 + Python [bitjws](http://github.com/deginner/bitjws) (stable)
 + Javascript [bitjws-js](http://github.com/deginner/bitjws-js) (beta)
 + Go bitjws-go (coming soon)

### Swagger

### Database
__SQLAlchemy__

### Redis

## TAPPs

### DeSW

### DeBroker

### DeExchange

### Trade Manager

## Other Projects

### Lamassu Upgrade

### Tigo CTM stack (Lamassu-based)

### Coin Launches

The Git Guild is helping at least one project launch a digital currency aka a coin. Though no special software has been commissioned yet, it is likely that an Initial Coin Offering (ICO) platform will need to be developed. This will serve as a dashboard both for the issuer and the buyers during the ICO period.

## Appendices

### Repositories


__Trustless Framework__

 + [bitjws](https://github.com/deginner/bitjws) - Bitcoin message signing and JWS combined to an autentication standard similar to bitid.

 + [flask-bitjws](https://github.com/deginner/flask-bitjws) - A flask plugin for creating bitjws and swagger powered API servers. The standard Git Guild http server.

 + [bravado-bitjws](https://github.com/deginner/bravado-bitjws) - A universal Python client for flask-bitjws servers.

 + [bitjws-js](https://github.com/deginner/bitjws-js) - (beta) A Javascript library for bitjws authentication, signing and verification.

 + [bitjws-js-client](https://github.com/deginner/bitjws-js-client) - (beta) A universal Javascript client for flask-bitjws servers.

 + [bitjws-sockjs-server](https://github.com/deginner/bitjws-sockjs-server) - (beta) A SockJS server that authenticates using bitjws.


__TAPPs__

 + [desw](https://github.com/deginner/desw) - (beta) A multi-currency hot wallet service available via API.

 + [desw-dashd](https://github.com/deginner/desw-dashd) - A dashd plugin for the desw service.

 + [desw-bitcoind](https://github.com/deginner/desw-bitcoind) - A bitcoind plugin for the desw service.

 + [desw-crypto-capital](https://github.com/deginner/desw-crypto-capital) - (alpha) A Crypto Capital plugin for the desw service.

 + [de-broker](https://github.com/deginner/de-broker) - (alpha) a fixed-price cryptocurrency brokerage ala Shapeshift

 + [exchange-node](https://github.com/deginner/exchange-node) - (beta) a bid/ask exchange engine and orderbook.

 + [trade-manager](https://github.com/deginner/trade-manager) - (coming soon) An exchange client manager for manual or automated trading on popular cryptocurrency exchanges.


__Third Party TAPPs__

 + [Crypto Capital v3 API](http://cryptocap.github.io/ccapi-v3-docs/) - Crypto Capital's latest API (private source code) uses the Trustless Application framework.


__Git Guild Meta Projects__

 + [gitguild command software](https://github.com/deginner/gitguild) (pre-alpha)

 + [gitguild.com website](https://github.com/deginner/gitguild_website) (not live)

### Glossary
