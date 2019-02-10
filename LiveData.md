States can also be subscribed using `LiveData`
```
kaskade.stateLiveData()
```

It has a **[Dam](https://github.com/gumil/Kaskade/wiki/Flow)** counterpart `DamLiveData`
```
kaskade.stateDamLiveData()
```

In Android, always consider using `LiveData` as it has lifecycle support to avoid memory leaks. Note that `LiveData` does not handle `SingleEvents` and a `DamLiveData` must be used for this case.