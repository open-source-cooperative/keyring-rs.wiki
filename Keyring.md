This document provides a high-level introduction to a Rust-language application and programming infrastructure known as the _keyring_. All keyring users should read this introduction, which is written for programmer and non-programmer alike.

## Secrets

As long as there have been computers, those computers have been storing (and trying to protect) secrets, from passwords to encryption keys to personal information about users. There are literally thousands of programs on the market whose primary job is to keep their user’s secrets both safe from prying eyes and accessible to the right eyes when needed. So great is the need for secure, unguessable secrets in all aspects of our daily life, that *password keepers*—programs that help you invent and organize your passwords—have become indispensable for all computer and mobile device users.

In any program that makes use of secrets, there are three main layers:

* The user interface layer.
* The naming/organization system for secrets.
* The secure storage system for secrets.

The goal of the keyring infrastructure is to provide a plug-and-play system of components that handle the bottom two of these three layers, leaving programmers free to focus on the interface layer in what they are building.

### Naming Secrets

A common approach to naming secrets is to use the answers to two questions: who wants the secret, and who owns the secret?

* The entity _wanting_ the secret is typically an application of some kind. For example, this might be an interactive website or an app that descrypts and displays an encrypted document.
* The entity *owning* the secret is typically an account belonging to the person who made up the secret. For example, this might be the login name for a website or a person’s email address.

Keyring uses this approach to naming secrets, calling the answer to the “who wants it” question the _service_ and the answer to the “who owns it” question the _user_. The standard term used by all keyring software for a “named secret” is an _entry_, so each entry is identified by its service and its user, both of which are strings.

### Storing Secrets

In computer jargon, labeled secrets are often called _credentials_, so the systems that store them are called _credential stores_. Credential stores are typically full-fledged password keepers in their own right, having their own user interface (for authenticating users and getting permission to share passwords), their own way of labeling/organizing secrets, and their own secure storage system. In addition, most credential stores offer an API layer that allows other applications to use them for password storage.

The keyring infrastructure works by standardizing an API for talking to credential stores. First, a developer builds a _credential-store module_ for keyring which bridges the gap between the keyring-standard API and a specific credential store’s API. Once that’s done, all keyring client programs can use that module to store their entries in that credential store.

Keyring credential-store modules exist for the built-in OS credential managers on Mac, Win, Linux, and Android, and also for the Secret Service API which is implemented by many password keepers on many OSes. The latest release of the [keyring CLI](https://crates.io/crates/keyring) should always contain an up-to-date list of available stores.

## The Keyring Ecosystem

The keyring ecosystem has four parts:

* The keyring sample applications, described further [in this document](Keyring-Applications), provide the ability to store and retrieve secrets from any keyring-compatible credential store. These applications include a [Rust-based command-line interface](https://crates.io/crates/keyring) (sources [here](https://github.com/open-source-cooperative/keyring-rs)), a [Python module](https://pypi.org/project/rust-native-keyring/) (sources [here](https://github.com/open-source-cooperative/keyring-for-python/)), and a Tauri v2-based [Keyring Demo application](https://web.crabnebula.cloud/brotskydotcom/keyring-demo/releases) (sources [here](https://github.com/open-source-cooperative/keyring-demo/), iOS/macOS beta [here](https://testflight.apple.com/join/9XuKdBtS), Android beta available by sending email to `keyring-demo` at `brotsky.com`).
* The [keyring crate](https://crates.io/crates/keyring), described further in [this document](Keyring-Crate), which provides a single entry point that most client application developers use to access the ecosystem.
* The [keyring-core crate](https://crates.io/keyring-core), described further [in this document](Keyring-Core), which provides the keyring APIs used to build both client applications (which create and use entries) and credential stores (which securely store credentials).
* The keyring-compatible credential stores, which provide the secure storage for keyring-based applications. The latest release of the [keyring crate](https://crates.io/crates/keyring) contains a list of credential stores available for use in keyring-based applications along with [instantiation code](https://github.com/open-source-cooperative/keyring-rs/tree/main/src/stores) for each of them.

Developers of client applications that use the keyring will be most interested in the keyring applications (for testing purposes) and the client APIs in the keyring-core (which are also surfaced in the [keyring crate](https://crates.io/crates/keyring)).

Developers of credential store modules for the keyring will be most interested in the keyring applications (for testing purposes) and the credential storage APIs in the keyring-core. Once their credential stores are ready for use, they should submit a PR to the [keyring crate repo](https://github.com/open-source-cooperative/keyring-rs) that makes their store available in the [keyring crate](https://crates.io/crates/keyring).
