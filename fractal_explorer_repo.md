# 🌌 Fractal Explorer - Interaktywny Generator Fraktali

Nowoczesna aplikacja webowa do eksploracji i generowania pięknych fraktali matematycznych w czasie rzeczywistym.

![Fractal Preview](https://img.shields.io/badge/Status-Active-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow)

## ✨ Cechy

- 🎨 **Interaktywne generowanie** - Zmieniaj parametry na żywo i obserwuj zmiany
- 🔍 **Zoom i nawigacja** - Eksploruj nieskończone szczegóły fraktali
- 🎯 **Różne typy fraktali** - Mandelbrot, Julia, Burning Ship, Dragon Curve
- 🌈 **Kolorowe palety** - Ponad 10 różnych schematów kolorów
- 💾 **Zapis obrazów** - Eksportuj swoje dzieła w wysokiej rozdzielczości
- ⚡ **Wydajność** - Wykorzystuje WebGL dla szybkiego renderowania
- 📱 **Responsywność** - Działa na desktop i mobile

## 🚀 Demo na żywo

[👉 Zobacz demo tutaj](https://twoja-strona.github.io/fractal-explorer)

## 📸 Zrzuty ekranu

### Zestaw Mandelbrota
![Mandelbrot Set](/screenshots/mandelbrot.png)

### Zestaw Julii
![Julia Set](/screenshots/julia.png)

### Burning Ship
![Burning Ship](/screenshots/burning-ship.png)

## 🛠️ Technologie

- **Frontend**: Vanilla JavaScript (ES6+), WebGL, Canvas API
- **Styling**: CSS3 z animacjami i gradientami
- **Matematyka**: Liczby zespolone, iteracje fraktalne
- **Performance**: Web Workers dla obliczeń w tle

## 📦 Instalacja

```bash
# Sklonuj repozytorium
git clone https://github.com/twoja-nazwa/fractal-explorer.git

# Przejdź do katalogu
cd fractal-explorer

# Otwórz w przeglądarce (lub użyj lokalnego serwera)
open index.html
```

### Użycie z serwerem lokalnym (zalecane)

```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000

# Node.js (npx)
npx serve .
```

## 🎮 Jak używać

1. **Wybór fraktala** - Użyj menu dropdown aby wybrać typ fraktala
2. **Nawigacja** - Kliknij i przeciągnij aby przesunąć widok
3. **Zoom** - Użyj kółka myszy lub przycisków +/- do powiększania
4. **Parametry** - Dostosuj iteracje, kolory i inne ustawienia w panelu bocznym
5. **Zapis** - Kliknij "Zapisz obraz" aby pobrać PNG w wysokiej jakości

### Skróty klawiszowe

- `R` - Reset widoku
- `S` - Zapisz obraz
- `Space` - Pauza/wznów animację (dla fraktali animowanych)
- `1-9` - Szybkie zmiany palet kolorów

## 🔬 Algorytmy fraktali

### Zestaw Mandelbrota
```javascript
// Dla każdego punktu c w płaszczyźnie zespolonej
z₀ = 0
z_{n+1} = z_n² + c
// Jeśli |z| > 2 po n iteracjach, punkt nie należy do zestawu
```

### Zestaw Julii
```javascript
// Stała c, dla każdego punktu z₀ w płaszczyźnie
z_{n+1} = z_n² + c
// Podobna logika jak Mandelbrot, ale inne podejście
```

## 🎨 Palety kolorów

- **Classic** - Tradycyjne niebiesko-białe gradients
- **Fire** - Gorące czerwone i pomarańczowe tony
- **Ocean** - Spokojne błękity i zielenie
- **Psychedelic** - Żywe, kontrastujące kolory
- **Monochrome** - Elegancka czerń i biel
- **Rainbow** - Pełne spektrum kolorów
- **Sunset** - Ciepłe kolory zachodu słońca

## 🏗️ Struktura projektu

```
fractal-explorer/
├── index.html              # Główna strona
├── css/
│   ├── main.css            # Główne style
│   └── fractal-canvas.css  # Style dla canvas
├── js/
│   ├── fractal-engine.js   # Silnik obliczeń fraktalnych
│   ├── fractal-renderer.js # Renderer WebGL
│   ├── color-palettes.js   # Definicje palet kolorów
│   ├── ui-controls.js      # Kontrolki interfejsu
│   └── main.js            # Główna logika aplikacji
├── shaders/
│   ├── vertex.glsl        # Vertex shader
│   └── fragment.glsl      # Fragment shader dla fraktali
├── screenshots/           # Zrzuty ekranu do README
└── examples/             # Przykłady ciekawych parametrów
    ├── mandelbrot-presets.json
    └── julia-presets.json
```

## 🧮 Matematyka za kulisami

Projekt wykorzystuje fascynujące właściwości matematyki:

- **Liczby zespolone** - a + bi
- **Iteracje nieliniowe** - z² + c
- **Teoria chaosu** - wrażliwość na warunki początkowe
- **Geometria fraktalna** - samopodobieństwo w różnych skalach

### Przykład obliczeń

```javascript
function mandelbrotIteration(cx, cy, maxIterations) {
    let zx = 0, zy = 0;
    let iteration = 0;
    
    while (zx * zx + zy * zy < 4 && iteration < maxIterations) {
        let temp = zx * zx - zy * zy + cx;
        zy = 2 * zx * zy + cy;
        zx = temp;
        iteration++;
    }
    
    return iteration;
}
```

## 🎯 Funkcje do dodania

- [ ] **Więcej typów fraktali** - Sierpinski Triangle, Koch Snowflake
- [ ] **3D fraktale** - Mandelbulb, Julia 3D
- [ ] **Animowane parametry** - Automatyczne zmiany c w czasie
- [ ] **Współdzielenie** - Linki do konkretnych widoków
- [ ] **VR/AR support** - Immersywne doświadczenie fraktali
- [ ] **Machine Learning** - Automatyczne odkrywanie ciekawych obszarów

## 🤝 Współpraca

Contributions are welcome! Sprawdź [CONTRIBUTING.md](CONTRIBUTING.md) dla guidelines.

### Jak pomóc:

1. Fork projektu
2. Stwórz branch dla swojej funkcji (`git checkout -b feature/AmazingFeature`)
3. Commit zmian (`git commit -m 'Add some AmazingFeature'`)
4. Push do branch (`git push origin feature/AmazingFeature`)
5. Otwórz Pull Request

## 📈 Performance Tips

- Używamy **Web Workers** dla ciężkich obliczeń
- **WebGL shaders** dla renderowania GPU
- **RequestAnimationFrame** dla płynnych animacji
- **Adaptive sampling** - mniej próbkowania dla szybszych preview

## 🐛 Zgłaszanie błędów

Jeśli znajdziesz bug lub masz pomysł na nową funkcję:

1. Sprawdź [Issues](https://github.com/twoja-nazwa/fractal-explorer/issues)
2. Stwórz nowy issue z detailed opisem
3. Użyj odpowiednich labels (bug, enhancement, question)

## 📄 Licencja

Ten projekt jest na licencji MIT - zobacz [LICENSE.md](LICENSE.md) dla szczegółów.

## 🙏 Podziękowania

- **Benoit Mandelbrot** - Za odkrycie zestawu Mandelbrota
- **Gaston Julia** - Za pionierskie prace nad zestawami Julia
- **Community** - Za inspiration i feedback

## 📚 Zasoby edukacyjne

- [Chaos: Making a New Science](https://en.wikipedia.org/wiki/Chaos:_Making_a_New_Science)
- [The Fractal Geometry of Nature](https://en.wikipedia.org/wiki/The_Fractal_Geometry_of_Nature)
- [3Blue1Brown - Fractals](https://www.youtube.com/watch?v=NGMRB4O922I)

---

**Stworzono z ❤️ i matematyką**

[⬆ Powrót na górę](#-fractal-explorer---interaktywny-generator-fraktali)