# Storage manager

The storage manager is a class that is responsible for managing the storage of the extension. Everything stored to the chrome.storage API is done through this class.

## UML class diagram

```mermaid
classDiagram

class StorageManager{
    -SyncStorageArea _storage
    +get(key: storageKey): Promise<any>
    +set(key: storageKey, value: any): Promise<void>
}
```

## Methods

### `get(key: storageKey): Promise<any>`

This method is used to retrieve the value associated with the given `storageKey` from the storage. It returns a Promise that resolves with the value. <!-- If the storageKey does not exist in the storage, the Promise resolves with undefined. -->

### `set(key: storageKey, value: any): Promise<void>`

This method is used to set the value associated with the given `storageKey` to the given `value` in the storage. It returns a Promise that resolves when the value has been set.
