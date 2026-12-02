# Rozpoznawanie sylwetki w filmie

Pliki z pakietu npm `@mediapipe/pose` 0.5.1675469404 (Google, licencja Apache 2.0, tekst w `LICENSE-mediapipe.txt`), bez zmian.
Używa ich „Porównanie z nagraniem”: model działa w przeglądarce, film nie jest nigdzie wysyłany.
Aplikacja pobiera te pliki dopiero przy pierwszym porównaniu i trzyma je w osobnej pamięci podręcznej (`dziennik-pose-1`).

- `pose.js`, `pose_solution_*` – biblioteka (WebAssembly, z SIMD i bez)
- `pose_web.binarypb` – opis przetwarzania
- `pose_landmark_full.tflite` – model 33 punktów ciała (wersja „full”)
