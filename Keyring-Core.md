This is an in-depth document about the [keyring-core crate](https://crates.io/keyring/keyring-core). It’s meant for programmers who have read the [Keyring introduction document](./Keyring), which defines many of the terms used here. This document provides a lot of background information about API design and usage beyond that found in [the API docs](https://docs.rs/keyring-core). It should be helpful to read whether you are developing a client application that uses the keyring API or a credential store module for a keyring-based app.

## Keyring-core Structure

The [keyring-core module](https://crates.io/keyring/keyring-core) provides two API layers for developers:

* The _client_ layer, for writing programs that use keyring to store secrets for users.
* The _credential store_ layer, for writing credential-store modules.

In addition, keyring-core provides two testing-only credential-store modules:

* The _mock_ module, which allows clients to mock errors as well as success on calls.
* The _sample_ module, which provides a cross-platform, persistent store for client development and a code template for credential-store development.

Neither of the credential stores provided by keyring-core are either secure or robust, and neither should be used in production applications.

## Keyring-core Client Layer

The client layer of the keyring core is organized around the `Entry` object, a concrete object that represents a named secret. Clients create an entry by providing a service and user name to identify the entry, and then operations on the entry are used to store, retrieve, and forget the the entry’s secret. Here is a complete sample program, albeit one that does absolutely nothing useful:

```rust
use keyring_core::{set_default_store, mock, Entry, Result};

fn main() -> Result<()> {
    set_default_store(mock::Store::new());
    let entry = Entry::new("my-service", "my-name")?;
    entry.set_password("topS3cr3tP4$$w0rd")?;
    let password = entry.get_password()?;
    println!("My password is '{password}'");
    entry.delete_credential()?;
    unset_default_store();
    Ok(())
}
```

Most keyring-compatible applications can do everything they need with the calls demonstrated here, which work consistently across every keyring-compatible credential store. The rest of the client layer is for use by keyring applications that either need detailed control over specific credential stores, or that interoperate with non-keyring applications that use those stores.

### History of the Client API

The original, very-simple design for the v1 keyring client API made the following assumptions:

1. The only kind of secret being stored in the keyring was a human-readable string.
2. There was only one credential store available on each platform, and only the keyring code directly accessed that store.
3. No other programs would be accessing (or creating) the credentials that were being used by keyring.

With these assumptions, the `Entry::new` API was all applications needed for entry creation, there was a 1-1 relationship between entries with passwords and credentials in the store, and keyring client programs never needed to know which credential store was in use. It also meant, however, that a keyring client application could never share passwords with a third-party application unless the storage conventions used by that other application exactly matched those used by keyring.

As the number of keyring clients grew, more and more of them started to ask for better interoperability with third-party applications. These requests led to many API extensions in the v2 and v3 keyring APIs:

- `Entry::new_with_target`, which allowed limited configurability of the mapping from entry to credential.
- The `CredentialApi` and `CredentialStoreApi` traits, and their associated `Credential` and `CredentialStore` types, which allowed the introduction of new credential stores.
- `Entry::new_with_credential`, which allowed entries to manage an existing credential in the store without knowing its corresponding `service` or `user` values (if any).
- The `Ambiguous` error, which allowed discovery of conflicting credentials written by non-keyring clients.

With the splitting of keyring into two crates—the API crate [keyring-core](https://crates.io/crates/keyring-core) and the application crate [keyring](https://crates.io/crates/keyring)—it’s now possible for client applications to control exactly which credential store(s) they use, regardless of OS platform, and also for them to fully interoperate with other clients of those stores. Which does not mean that clients today _have_ to be more complicated than the clients of keyring v1 were, or that they _have_ to interoperate with other clients. For the vast majority of client applications—those for whom the original assumptions above still hold—the simple code they would have written for keyring v1 will still work today.

### Specifiers vs. Wrappers

There are two sources of `Entry` objects:

* Those created by the client using the `new`, `new_with_target`, and `new_with_options` APIs. These entries are called _specifiers_, because the client specifies a `service` and `user`.
* Those created by the credential store and returned from `get_credential`, `search_for_credentials`, or an `Ambiguous` error. These entries are called _wrappers_, because each wraps an existing credential in the underlying store.

Both specifiers and wrappers represent credentials, but in different ways:

* A specifier is what mathematicians call an _intensional_ representation: it provides a specification that is resolved by the credential store at time of use, so the identity of the credential represented may vary over time.
* A wrapper is what mathematicians call an _extensional_ representation: it holds a credential identity and always refers to the credential with that identity.

There is a natural duality between intensional and extensional representations, and there are calls on entries which reflect this:

* If a client wants to know which specific credential an entry refers to at a specific time, they can call `get_credential` to obtain a wrapper around that credential. 
* If a client wants to know the `service` and `user` values that are associated with an entry, they can call `get_specifiers`. Not every wrapper will have specifiers, as not every credential in a store is addressible by keyring.

Keyring client applications, by and large, deal exclusively with specifiers. They know their user’s identity, and they know what service their user is accessing, so they construct a specifier entry with that information and set or retrieve the password for that entry, relying on the credential store to create a new credential or find an existing one that matches that specification. It is only keyring clients that have to interoperate with non-keyring clients, or who are doing migration of legacy data left by an earlier version of keyring, that make use of wrappers.

### Attributes

Many credential stores, in addition to storing secrets in credentials, allow them to be decorated with additional information, called _attributes_. The keyring client API exposes this capability in a cross-platform way by providing two calls:

* `get_attributes` returns key-value string pairs that the store can use to expose decorations on the underlying credential.
  
* `update_attributes` asks the store to update any existing decorations with those provided by the client.
  

Stores often use the `get_attributes` call to expose attributes that cannot be updated, such as the store-specific identity of a credential. Consult the documentation of each credential store provider to understand what attributes are exposed and which can be updated by clients.

### Ambiguity

Although the keyring API names credentials using just `service` and `user` strings, most credential stores don’t. Thus, each credential store provider must map the `service` and `user` strings onto the native credential store’s identification strings and/or credential attributes when looking for existing credentials or creating new ones.

As long the only entity writing credentials into the store is the keyring client, it doesn’t much matter what conventions the credential store provider uses for identifying credentials, because there’s no chance of confusion with those created by another client. But the minute you have other clients writing into the credential store, the potential for ambiguity arises, especially if those other clients are *trying* to interoperate with the keyring provider.

For example, let’s look at the Secret Service, a popular credential store on Linux, whose entries we will refer to as _items_. The Secret Service has a unique identifier for each item, but that identifier is generated by the Secret Service and cannot be altered by clients such as the keyring credential store provider, so it can’t be used to encode service and user values. Instead, the Secret Service offers the ability to annotate items with arbitrary key/value attributes, and to search for items by those attributes. So let’s suppose our credential store provider puts the user and service values on its items as attributes. Next, let’s suppose that there’s a Python client that does the same thing (in fact there is, and it’s also called `keyring` 😜 - it was the module that inspired the creation of Rust’s `keyring`). So far, there’s no problem: the two providers (one Rust, one Python) are working exactly the same way, and each will recognize items created by the other properly.

But now let’s suppose that the two providers, although they agree that user and service names are case-insensitive, implement that requirement in different ways: the Python provider lowercases each entry before storing it and does a case-sensitive search for the store attributes, while the Rust provider leaves the case of entries alone and does a case-insensitive search for the store attributes. Then consider this scenario:

* A user on the Rust side sets the password for an entry for service `Foo` and user `Bar`. This writes an item with attributes `Foo` and `Bar` into the store.
* A user on the Python side tries to read the password for service `Foo`, user `Bar`. The provider looks for an item with attributes `foo` and `bar` into the store but doesn’t find one. So the user sets the password again, creating a new item with attributes `foo` and `bar`.
* Back on the Rust side, the original user goes to get the password for service `Foo` and user `Bar`. The provider does its case-insensitive search, and discovers *two* matching entries.

Holy Hubbel Telescope, Batman! This scenario has actually occured in the field, although it was due to client disagreement about conventions, rather than credential store provider disagreement.

While there is a requirement that all the entries for a given `<service, user>` pair match the *same* credential, there is no requirement that an entry for a given `<service, user>` pair can only match _one_ credential. When a credential store provider finds two or more credentials in a store that match a given `Entry`, we say that the `Entry`  in such cases is _ambiguous_, and any operation on such an entry will produce an `Ambiguous` error whose value is a list of wrapper entries, one for each matching credential. Clients can work with these entries in one of two ways:

* They can use `Entry` calls to get or set secrets, get or update attributes, or delete an ambiguous credential from the store. This approach can be used regardless of the underlying store.
* They can downcast the `Entry` to the appropriate concrete credential type for the underlying store, and then use calls on that type to do credential management. This allows very fine-grained control of the ambiguous credentials, but requires that the client know the store and its API.

There is an example program in the [keyring-core crate](https://crates.io/crates/keyring-core) that demonstrates these two approaches.

### Startup

Before a keyring client can start using entries, it must instantiate a credential-store provider. As demonstrated in the example program above, this is typically done at application startup, as part of setting the default credential store to the instantiated provider. If an application does set the default credential store, it should be sure to “unset” that store when shutting down, so that its resources can be properly released (allowing the store to properly clean up any persistent connections).

## Keyring-core Credential Store Layer

The credential store layer of the keyring core is a _service provider_ interface: it defines two traits that are implemented by credential store module providers. Those traits are:

* `Credential`. Each concrete `Entry` object in the client layer contains a concrete object created by the credential store provider that implements the `Credential` trait. This trait has all the same calls that are made available to clients on an `Entry`, and an `Entry` indirects all these calls to its contained `Credential`. Thus, everything that was said above about specifiers vs. wrappers applies to the concrete objects that implement `Credential`; it is the concrete objects that implement the `Credential` trait that know how to resolve specifiers to existing credentials, or can hold the ID of an existing credential in a wrapper.
* `CredentialStore`. Each credential store provider module provides a factory for one or more credential stores it makes available to clients. These credential stores are concrete objects that implement the `CredentialStore` trait. One call in this trait constructs the `Entry` object for a given service and user. Another allows clients to search the store for existing credentials.

It defines a public function `register-store` that can be called by clients to get information about the availability of the store. This function must be available on all platforms even if the credential-store module’s availability is platform-specific.







