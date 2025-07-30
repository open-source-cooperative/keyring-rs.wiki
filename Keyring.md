This document provides a high-level introduction to a Rust-language application and programming infrastructure known as the _keyring_. All keyring users should read this introduction. Although most keyring users are programmers, this introduction is written for programmer and non-programmer alike.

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
* The entity *owning* the secret is typically an account beloging to the person who made up the secret? For example, this might be the login name for a website or a person’s email address.

Keyring uses this approach to naming secrets, calling the answer to the “who wants it” question the _service_ and the answer to the “who owns it” question the _user_. The standard term used by all keyring software for a “named secret” is an _entry_, so each entry is identified by its service and its user, both of which are strings.

### Storing Secrets

In computer jargon, labeled secrets are often called _credentials_, so the systems that store them are called _credential stores_. Credential stores are typically full-fledged password keepers in their own right, having their own user interface (for authenticating users and getting permission to share passwords), their own way of labeling/organizing secrets, and their own secure storage system. In addition, most credential stores offer an API layer that allows other applications to use them for password storage.

The keyring infrastructure works by standardizing an API for talking to credential stores. First, a developer builds a _credential-store module_ for keyring which bridges the gap between the keyring-standard API and a specific credential store’s API. Once that’s done, all keyring client programs can use that module to store their entries in that credential store.

Keyring credential-store modules exist for the built-in OS credential managers on Mac, Win, Linux, and Android, and also for the Secret Service which runs many OSes. The latest release of the [keyring application](https://crates.io/crates/keyring) should always contain an up-to-date list of available stores.

## The Keyring Ecosystem

The keyring ecosystem has three parts:

* The keyring application, described further [in this document](Keyring-Application), which provides a command-line interface (CLI) for creating entries and storing them in or retrieving them from a keyring-compatible credential store.
* The [keyring-core module](https://crates.io/keyring-core), described further [in this document](Keyring-Core), which provides the keyring APIs used to build both client applications which create and use entries and the credential stores which keep them safe.
* The keyring-compatible credential stores, which provide the secure storage for keyring-based applications. As mentioned above, the latest release of the [keyring application](https://crates.io/crates/keyring) should contain an up-to-date list of the credential stores available for use in keyring-based applications.

Developers of client applications that use the keyring will be most interested in the keyring application (for testing purposes) and the client API in the keyring-core. They may also want to provide a customized version of the keyring application to their users for help in diagnosing credential problems encountered in the field.

Developers of credential store modules for the keyring will be most interested in the keyring application (for testing purposes) and the credential storage APIs in the keyring-core. Once their credential stores are ready for use, they should submit a PR to the [keyring application repo](https://github.com/open-source-cooperative/keyring) that makes their store available in the application.

## The Keyring Application

## The Keyring Infrastructure

The keyring infrastructure has two parts:

* The keyring-core module, described further [in this document](Keyring-Core), which provides the keyring APIs used to build both applications and credential stores.
* The keyring-compatible credential stores, which provide the secure storage for keyring-based applications. As mentioned above, the latest release of the [keyring application](https://crates.io/crates/keyring) always contains an up-to-date list of the credential stores available for use in keyring-based applications.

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