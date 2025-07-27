# Keyring Core

This is a in-depth document about the [keyring-core module](https://crates.io/keyring/keyring-core). It’s meant for programmers who have read the [Keyring introduction document](./Keyring.md), which defines many of the terms used here. It provides a lot of background information about API design and usage beyond that found in [the API docs](https://docs.rs/keyring-core). It should be helpful to read whether you are developing a client application that uses the keyring API or a credential store module for a keyring-based app. 

## Simplicity vs. Interoperability 

The original, very-simple design for the v1 `keyring` API made the following assumptions:

1. There was only one credential store available on each platform, and only the `keyring` code directly accessed that store.
2. No other programs would be accessing (or creating) the credentials that were being used by `keyring`.

With these assumptions, the `Entry::new` API was all you needed for entry creation, `set_password` never failed, and keyring client programs never needed to know which credential store was in use or how entries were mapped to credentials in that store. It also meant, however, that a keyring client application could never share secrets with a third-party application unless the storage conventions used by that other application exactly matched those used by `keyring`.

As the number of keyring clients grew, more and more of them started to ask for better interoperability with third-party applications. These requests led to many API extensions in the v2 and v3 keyring APIs:

- `Entry::new_with_target`, which allowed limited configurability of the mapping from entry to credential.
- The `CredentialApi` and `CredentialStoreApi` traits, and their associated `Credential` and `CredentialStore` types, which allowed the introduction of new credential stores.
- `Entry::new_with_credential`, which allowed entries to refer directly to an existing credential in the store without knowing its `service` or `user` values (if any).
- The `Ambiguous` error, which allowed discovery of conflicting credentials written by non-keyring clients.

With the splitting of `keyring` into two crates—the API crate [keyring-core](https://crates.io/crates/keyring-core) and the application crate [keyring](https://crates.io/crates/keyring)—it’s now possible for clients to control exactly which credential store(s) they use, regardless of OS platform, and also for them to fully interoperate with other clients of those stores. Which does not mean that clients today _have_ to be more complicated than the clients of `keyring` v1 were, or that they _have_ to interoperate with other clients. For the vast majority of client applications—those for whom the original assumptions above still hold—the simple code they would have written for `keyring` v1 will still work today.

## Naming Secrets

As explained in the introduction, `keyring` names secrets using a pair of strings: `<service, user>`. These strings are then passed to the `CredentialStoreApi::build` entry of the default store, from which the return value is a `Credential` object that specifies which credential in the store should be used to store that entry’s secret. For example, the `Sample` store included in the keyring-core maintains a “master” hash table whose keys are `<service, user>` pairs and whose values are the credentials that hold the secrets for those pairs. The `Credential` object produced by the `Sample` store `build` function captures the `<service, user>` pair specified for the `Entry` as the key to look up in the master table; that is, its specification of which credential holds the password can be thought of as “the credential which is the value of the master hash table key `<service, user>`”.

It’s common to assume that a `Credential` object always refers to a specific existing credential, but in most cases they don’t. Whenever a `Credential` object is built for an entry that doesn’t yet have a password, there won’t be a credential in the store that it could refer to. (If there were, that credential’s secret would be considered the entry’s password.) `Credential` objects should be thought of as a “recipe” for how to find a credential in the store, and that recipe can vary greatly in specificity. Yes, a recipe might contain the ID of a specific credential (and we will see an example of this below, when we discuss [Ambiguity](#ambiguity)), but it may also just give a way to search the store for the credential, as we saw above for a `Sample` store `Credential` object.

It is a requirement on credential stores that two entries built with the same `<service, user>` pair produce `Credential` objects with the same specification. In the case of the sample store, this is clearly true: the two `Credential` objects for two entries with the same `<service, user>` pair will have the same hash table key, so they will specify the same credential in the store. No matter which entry is used to set or get a password, the same credential will be used.

## Ambiguity

There is no requirement on credential stores that the specification in the `Credential` for a given `<service, user>` pair must only match _one_ credential in the store. In the `Sample` store, for example, the value of an entry in the master hash table is not a single credential, it’s a secondary hash table from UUID to credential. Thus it’s possible for two existing credentials, each identified by a different UUID, to be found in the master hash table against a single `<service, user>` key. In this case, any `Credential` object built for an entry with that `service` and `user` will match more than one credential. We say that the `Entry` (and the built `Credential` object) in such cases is _ambiguous_.

Pretty much any operation on an ambiguous `Entry` will produce an `Ambiguous` error from the credential store backing the entry, and the value of the error will be a list of `Credential` objects, each of which specifies exactly one of the matching credentials in the store. Clients can work with these `Credential` objects in one of two ways:

* They can wrap each credential with an `Entry` using `new_with_credential`, and then use `Entry` calls to get or set secrets, get or update attributes, or even delete the credential from the store. This approach can be used regardless of the underlying store, so clients don’t have to know its details.
* They can downcast the credential to the appropriate concrete credential type for the underlying store, and then use calls on that type to do credential management. This allows very fine-grained control of the ambiguous credentials, but requires that the client know the store and its API.

For example, suppose the `Sample` store contained two credentials for the pair `<s1, u1>`, one with UUID `uuid1` and one with UUID `uuid2`. If we create an `Entry` for `<s1, u1>` and try to read its password, we will get an `Ambiguous` error whose value is a list of two `Credential` objects. Both the returned `Credential` objects will contain `<u1, s1>` as their master table hash key, but one will additionally contain `uuid1` and the other will additionally contain `uuid2`. Note that neither of the `Credential` objects returned in the error is ambiguous: they both refine the original specification by adding the UUID field to ensure they can only match one credential. Thus, if we wrap entries around each of the two, we can inspect them (e.g., see what `UUID` value is returned by `get_attributes`), set one of their passwords successfully (with `set password`), and resolve the ambiguity in future by deleting the other one (with `delete_credential`).

### Sources of Ambiguity

The only way an `Entry` can be ambiguous is that a credential-store-specific client used credential-store-specific calls to create ambiguous credentials in the store. If a `keyring` client application sticks to the generic calls that work on every credential store, and no third-party application has written conflicting credentials into the store, there is no possibility of ambiguity.

In the `Sample` store example of ambiguity above, for instance, no matter how many times a client did `Entry::new(s1, u1)` and then `set_password` on the new entry, there would never be more than one credential for that pair of service and user.  In order to get the second credential created, a client would have to issue a call that uses the `Sample`-store-specific `target` modifier, such as this call: 

```rust
Entry::new_with_target("new, ambiguous entry", s1, u1)
```

In the `Sample` store, the `target` modifier means to always create a new credential with an empty password for the service and user, and assign the value of `target` as a comment attribute on the created entry. So issuing this call after already having set the password on the  `<s1, u1>` `Entry` would produce the second, ambiguous credential.

Most credential stores don’t offer modifiers that force the creation of (possibly ambiguous) credentials; the `Sample` store offers this so clients can easily set up ambiguous situations to test their code. With most credential stores, ambiguity arises from third-party clients whose conventions for creating credentials overlap partially but not completely with those used by a credential store module. For example, the [sync-secret-service-keyring](https://crates.io/crates/sync-secret-service-keyring) credential store module specifies that the credential holding the password for `Entry::new(s1, u1)` should have a `service` attribute of `s1` and a `username` attribute of `u1`, but it doesn’t require or forbid any other attributes on such a credential. If such a credential existed, and a third-party client for the Secret Service (such as the Gnome `secret-tool`) were to create an additional credential with those attributes plus a third, that credential would be seen as ambiguous with the existing one.

Not all credential store modules allow ambiguity. They prevent ambiguity by constructing each `Credential` object with a specification that can match at most one credential. For example, the WIndows Credential Manager allows its clients to assign a unique ID string to each credential they create, and then to retrieve credentials by that unique ID. The credential store module that uses the Windows Credential Manager for its storage maps the entry for pair `<s1, u1>` to the string `n.s1.u1`, where `n` is the length of `s1`, which ensures a 1-1 mapping between pairs and unique IDs. Thus, when this module goes to look up or set a password for an entry, there is only one possible credential it can find. There is no possibility of ambiguity.

## Attributes

Most credential stores, in addition to storing secrets in credentials, allow them to be decorated with additional information. The keyring API exposes this capability in a cross-platform way by providing two calls:

* `Entry::get_attributes` returns key-value string pairs that the store can use to expose  decorations on the underlying credential. Like [get_password](Entry::get_password), this call will fail unless there is an existing credential underlying this entry.
  
* `Entry::update_attributes` asks the store to update any existing decorations with those provided by the client. Unlike [set_password](Entry::set_password), this call will never cause the creation of a credential. You cannot force a credential to be decorated at creation time unless the store provides an entry modifier that can be used to request this.

Consult the docs of each credential store module to find out which attributes it exposes and which ones can be updated.