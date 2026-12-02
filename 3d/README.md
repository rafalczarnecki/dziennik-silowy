# Widok 3D — pliki zewnętrzne

- `three.min.js`, `GLTFLoader.js`, `OrbitControls.js` — biblioteka three.js r147 (licencja MIT, `LICENSE-three.txt`).
- `xbot.glb` — postać „X Bot” z Mixamo (Adobe), plik z przykładów three.js. Postacie Mixamo można używać bez opłat w projektach; nie są udostępniane jako osobny zasób.

Aplikacja pobiera te pliki dopiero przy pierwszym otwarciu widoku 3D; service worker trzyma je w osobnej pamięci (`dziennik-3d-1`), więc nie pobierają się ponownie po każdej aktualizacji aplikacji.
