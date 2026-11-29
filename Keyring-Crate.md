This is an in-depth document about usage of the [keyring crate](https://crates.io/crates/keyring), version 5.0 and above. It’s meant for developers who want to leverage the Keyring ecosystem from their application to create and manage passwords and other secret material. Such applications are called _keyring clients_.

## Standard Usage

A keyring client application works as follows:

* At build time, the application specifies which credential stores it wants to access by specifying one or more of the credential store features listed here (in alphabetical order), each annotated with the credential store crate it uses as a dependency. 
  (_N.B._ Because many credential stores are platform-specific, the dependency listed against each of these features may not be built on every platform. At runtime, trying to use a store that wasn’t built for the current platform will return a `NotSupportedByStore` error.)
  * `all_stores` - enables use of _all_ the stores shown below.
  * `android` - enables use of the [`android-native-keyring-store`](https://crates.io/crates/android-native-keyring-store).
  * `dsecret` - enables use of the Secret Service via the [`dbus-secret-service-keyring-store`](https://crates.io/crates/dbus-secret-service-keyring-store).
  * `keychain` - enables use of macOS keychains via the [`apple-native-keyring-store`](https://crates.io/crates/apple-native-keyring-store).
  * `keyutils` - enables use of Linux’s kernel-based Keyutils via the [`linux-keyutils-keyring-store`](https://crates.io/crates/linux-keyutils-keyring-store).
  * `protected` - enables use of macOS/iOS protected storage from sandboxed applications via the [`apple-native-keyring-store`](https://crates.io/crates/apple-native-keyring-store)
  * `sample` - enables use of the `sample` credential store provided by the [`keyring-core`](https://crates.io/crates/keyring-core). Use of this _insecure_, _demonstration_ store is strongly discouraged except for testing purposes.
  * `turso` - enables use of an encrypted, SQLite, [Turso](https://github.com/tursodatabase/turso) database via the [`db-keystore`](https://crates.io/crates/db-keystore).
  * `windows` - enables use of the Windows Credential Manager via the [`windows-native-keyring-store`](https://crates.io/crates/windows-native-keyring-store).
  * `zsecret` - enables use of the Secret Service via the [`zbus-secret-service-keyring-store`](https://crates.io/crates/zbus-secret-service-keyring-store).
  
* At startup, the application loads one or more of the feature-enabled credential stores using the glue code provided by the keyring crate for this purpose. There are a variety of ways to do this, depending on how the application works:
  * Most applications just want to use whichever store they enabled that works on their current platform. This can be done by invoking `use_platform_native_store_as_default` (or `use_platform_native_store_with_configuration_as_default`). This sets the default credential store used by `Entry::new`.
  * Some applications want to use a single store that they explicitly choose based on their own logic. This can be done by handing the feature name of the desired store to `use_known_store_as_default` (or `use_known_store_with_configuration_as_default`). This sets the default credential store used by `Entry::new`.
  * A few applications (or application plugins) want to be able to use credential stores without setting them as the default. This can be done by handing the feature/store name either to `load_known_store`, which returns the instantiated store, or to `add_known_store`, which registers the instantiated store under its name. (There are `_with_configuration` variants of both functions.)
* During its run, the application manages its secrets using the `Entry` objects. How it creates these objects depends on how it instantiated its credential store:
  * Applications which have set a default credential store use `Entry::new` (or `Entry::new_with_modifiers`) to create their entries.
  * Applications which have used `add_known_store` use `Entry::new_in_named_store` (or `Entry::new_in_named_store_with_modifiers`) to create their entries.
  * Applications which have used `load_named_store` use `Entry::new_in_store` (or `Entry::new_in_store_with_modifiers`) to create their entries.
* At shutdown, it’s advisable (although not required) for applications to explicitly release their credential stores. Once again, how this is done depends on how the credential store(s) were instantiated:
  * Applications which have set a default credential store use `unset_default_store`.
  * Applications which have used `add_known_store` use `drop_named_store`.
  * Applications which have used `load_named_store` release their references to the store.

## Legacy Mode

Earlier versions of this crate did all the setup of a default credential store automatically, relieving applications of the need to do that. Current versions of this crate provide a _legacy mode_, selected by specifying the `legacy` feature at build time, which replicates the behavior of those earlier versions.

When operating in legacy mode, no credential store setup is needed before applications can create entries with `Entry::new`, and no shutdown-time release of the default store is necessary. The crate automatically chooses a default credential store based on the OS, which must be one of macOS, Windows, or a *nix variant:

* On macOS, credentials are stored in the Login Keychain.
* On Windows, credentials are store in the Windows Credential Store.
* On *nix variants, credentials are stored in the Secret Service (accessed via user `dbus` session).

(_N.B._ Legacy mode does _not_ currently support Flatpak builds on \*nix, but support may be added for this in future.)

