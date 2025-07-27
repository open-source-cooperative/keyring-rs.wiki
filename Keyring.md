# Keyring

This document provides a high-level introduction to a Rust-language application and programming infrastructure known as the `keyring`. All `keyring` users should read this introduction. Although most keyring users are programmers, this introduction is written for programmer and non-programmer alike.

## Secrets

As long as there have been computers, those computers have been storing (and trying to protect) secrets, from passwords to encryption keys to personal information about users. There are literally thousands of programs on the market whose primary job is to keep their user’s secrets both safe from prying eyes and accessible to the right eyes when needed. So great is the need for secure, unguessable secrets in all aspects of our daily life, that *password keepers*—programs that help you invent and organize your passwords—have become indispensable for all computer and mobile device users.

In any program that makes use of secrets, there are three main layers:

* The user interface layer.
* The labeling/organization system for secrets.
* The secure storage system for secrets.

The goal of the `keyring` infrastructure is to provide a plug-and-play system of components that handle the bottom two of these three layers, leaving programmers free to focus on the interface layer in what they are building.

### Labeling Secrets

A common approach to labeling secrets is to use the answers to two questions: who wants the secret, and who owns the secret?

* The entity _wanting_ the secret is typically an application of some kind. For example, this might be an interactive website or an app that descrypts and displays an encrypted document.
* The entity *owning* the secret is typically an account beloging to the person who made up the secret? For example, this might be the login name for a website or a person’s email address.

`Keyring` uses this approach to labeling secrets, calling the answer to the “who wants it” question the _service_ and the answer to the “who owns it” question the _user_. Thus, in keyring, every secret is identified by two string values: the service and the user.

### Storing Secrets

In computer jargon, labeled secrets are often called _credentials_, so the systems that store them are called _credential stores_. Credential stores are typically full-fledged password keepers in their own right, having their own user interface (for authenticating users and getting permission to share passwords), their own way of labeling/organizing secrets, and their own secure storage system. In addition, most credential stores offer an API layer that allows other applications to use them for password storage.

The keyring infrastructure works by standardizing an API for talking to credential stores. First, a developer builds a _credential-store module_ for keyring which bridges the gap between the keyring-standard API and a specific credential store’s API. Once that’s done, all keyring client programs can use that module to store their secrets in that credential store.

Keyring credential-store modules exist for the built-in OS credential managers on Mac, Win, and Linux, and also for the Secret Service which runs many OSes. The latest release of the [keyring program](https://crates.io/crates/keyring) always contains an up-to-date list of available stores.

## The Keyring Program

The [keyring application](https://crates.io/crates/keyring) serves several purposes:

* It provides a command-line interface for storing and retrieving secrets from keyring-compatible credential stores.
* It provides a code template for developers wishing to build applications that use the keyring facilities for managing secrets.
* It provides an inventory of keyring-compatible credential stores with examples of how to use each of them in a working application.

The keyring application is a command-line interface modeled on the [redis-cli](https://github.com/redis/redis#using-redis-with-redis-cli). It is invoked with arguments that specify which credential store should be used. It then connects to that credential store and reads lines from the standard input, parsing and executing each line as a keyring command.

Developers who are developing keyring clients should read the source code of the keyring application. It provides examples of how you connect to a credential store at application startup, how you use both the basic and advanced features of the client API, and how you disconnect from a credential store at termination.

Developers who are developing keyring-compatible credential stores should prepare a PR for the keyring application that adds their store to those available in the application. This will ensure that potential clients will both know about their store and have a working example of how to connect to it properly. 

## The Keyring Infrastructure

The `keyring` infrastructure has two parts:

* The keyring-core module, described further [in this document](./Keyring-Core.md), which provides the keyring APIs used to build both applications and credential stores.
* The keyring-compatible credential stores, which provide the secure storage for keyring-based applications. As mentioned above, the latest release of the [keyring program](https://crates.io/crates/keyring) always contains an up-to-date list of the credential stores available for use in keyring-based applications.

The [keyring-core module](https://crates.io/keyring/keyring-core) provides two API layers for developers:

* The _client_ layer, for writing programs that use keyring to store secrets for users.
* The _credential store_ layer, for writing credential-store modules.

In addition, keyring-core provides two testing-only credential-store modules:

* The _mock_ module, which allows clients to mock errors as well as success on calls.
* The _sample_ module, which provides a cross-platform, persistent store for client development and a code template for credential-store development.

Neither of the credential stores provided by keyring-core are either secure or robust, and neither should be used in production applications.

### Keyring Client Layer

The client layer of the keyring core is organized around the `Entry` object. An `Entry` represents a credential in a credential store. Clients create an entry by providing a service and user name to identify the desired credential, and then operations on the entry are used to store, retrieve, and forget secrets. Here is a complete sample program, albeit one that does absolutely nothing useful:

```rust
use keyring_core::{set_default_store, mock, Entry, Result};

fn main() -> Result<()> {
    set_default_store(mock::Store::new());
    let entry = Entry::new("my-service", "my-name")?;
    entry.set_password("topS3cr3tP4$$w0rd")?;
    let password = entry.get_password()?;
    println!("My password is '{password}'");
    entry.delete_credential()?;
    Ok(())
}
```

Most keyring-compatible applications can do everything they need with the calls demonstrated here, which work consistently across every keyring-compatible credential store. The rest of the client layer is for use by keyring applications that either need detailed control over specific credential stores, or that interoperate with non-keyring applications that use those stores. 

### Keyring Credential Store Layer

The credential store layer of the keyring core is a _service provider_ interface: it defines two traits that are implemented on native credential store objects by credential store module providers. 

The first of these traits—the _CredentialApi_—has entries that directly mirror those on an `Entry`. Each entry created by the client layer wraps a _Credential_ object that implements this trait, and methods on the entry are implemented by the methods on the credential.

The second trait—the _CredentialStoreApi_—defines the two behaviors required of credential stores. One of these is to construct the Credential object to go into an entry for a given service and user. The other is to search the store for existing credentials that have a given service and user.