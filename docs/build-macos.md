# Build binari macOS per MAOP (`arm64` e `x86_64`)

## Principi generali
- Compilare le dipendenze in modo isolato dentro `work/deps/` per evitare conflitti con Homebrew o librerie di sistema.
- Forzare esplicitamente l'architettura (`-arch ${ARCH}`) per `arm64` e `x86_64`.
- Usare `-std=gnu17` (e `-std=gnu++17` per il C++) per evitare incompatibilità con standard più recenti sui nuovi SDK Xcode.

## Dipendenze PHP (con `curl`, `zip`, `intl`)
- **OpenSSL**: compilato statico (`no-shared`) in `work/deps/openssl`.
- **Oniguruma**: compilato statico in `work/deps/onig`.
- **libcurl**: compilato statico contro OpenSSL in `work/deps/curl`.
- **libzip**: compilato statico tramite **CMake** (`-DBUILD_SHARED_LIBS=OFF`) in `work/deps/libzip`.
- **ICU4C**: compilato statico in `work/deps/icu` per supportare `--enable-intl`.

## Errori noti e come leggerli
- **`ext/dom/attr.c` (`xmlFree` / `bool`)**: risolto forzando `-std=gnu17` in `CFLAGS`.
- **`C compiler cannot create executables` (exit 77)**: controllare `CFLAGS`, `CXXFLAGS`, `LDFLAGS` e `LIBS` per flag non accettati da `clang`/`ld` durante il test iniziale del compilatore.
- **Errori di linking su `libcurl` (`curl_easy_perform`)**: ispezionare `config.log` intorno a `curl_easy_perform` per vedere quali librerie/simboli mancano quando si collega staticamente `libcurl` + OpenSSL.

## Verifica post-build
- Controllare architettura e dipendenze con `file` e `otool -L`.
- Verificare l'archivio `.tar.gz` allegato alla Release e i campi `url`, `sha256` e `size_bytes` in `manifest.json`.
