# Hacker News reader (Kotlin, Clean Architecture)

Native Android app that lists recent mobile-related stories from the [Hacker News Algolia API](https://hn.algolia.com/api). Stories are cached locally, so the list still loads without a connection, and dismissed stories stay dismissed.

Written in 2021 to practice Clean Architecture on native Android.

## How it works

1. `NewsDataRepository` checks whether the network is available.
2. `NewsDataSourceFactory` returns the remote source (Retrofit) or the cache (Room).
3. The result is saved to the cache and mapped to domain entities.
4. Swiping a story away records its id as an exception in the cache.

## Layers

| Package | Responsibility |
|---|---|
| `domain` | Entities, repository contract and use cases (`GetNewsListUseCase`, `RemoveNewsUseCase`) |
| `data` | Repository implementation, data source selection and mappers |
| `remote` | Retrofit service and API models |
| `cache` | Room database, DAO and preferences |
| `presentation` | ViewModel, view models and mappers |
| `core` | Dagger modules, activities and adapters |

## Stack

Kotlin, RxJava 2, Dagger 2, Retrofit, Room, Glide. `minSdk 21`, `targetSdk 31`.

## Run the tests

```bash
./gradlew test
```

The project keeps its 2021 toolchain (Kotlin 1.5, Gradle 7.0), so use a compatible JDK such as 11.
