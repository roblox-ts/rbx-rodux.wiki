_(This is relevant as of 0.0.11)_


It's simple. Just add `Rodux.thunkMiddleware` to your middleware array, then explicitly define a function with the parameter type, that of which matches the store (`typeof MyStore`) - which should be something along the lines of `EnhancedStore<StoreType, ActionTypes, Rodux.ThunkMiddleware>`, but using `typeof MyStore` will save you from having to figure out the exact type.


Below is a simple example of how it's done.
```ts
const MyStore = Rodux.Store(rootReducer, preloadedState, [Rodux.thunkMiddleware]);

MyStore.dispatch<typeof MyStore>(store => {
    // can use store.dispatch 👍 
});
```

If you want to make the type separate, you can use `type`.
```ts
const MyStore = Rodux.Store(rootReducer, preloadedState, [Rodux.thunkMiddleware]);
type MyStoreType = typeof MyStore;

MyStore.dispatch<MyStoreType>(store => {
    // can use store.dispatch 👍 
});
```