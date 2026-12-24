# Wreckwright

Fryst publicering av prototypen v0 (24 december 2026). Tobias ville ha ut spelet precis som det var och använder adressen https://h0bb3.github.io/wreckwright/ i en video. Ändra inte spelet här utan att han bett om det. Senare versioner byggs på annan plats.

- `index.html` är originalfilen `wreckwright-v0.html` (sha256 `cf2b3fe2ecc7d53055662daebb7ab739d4e71b5fb72026a303d7a0721a3e6937`) med två tillägg: raden om att det är en prototyp (dold i strid och svets, där skärmhöjden är uträknad) och en tom ikon så att webbläsaren inte loggar 404.
- Raden ska länka till Loggen när inlägget om spelen finns.
- Spelet sparar i `localStorage` under `wreckwright-1`. Flight log är spelarens egen lista och skickas ingenstans. Ingen telemetri ska läggas till.
- Pages läser roten på main. Det finns inget byggsteg.
