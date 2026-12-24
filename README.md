# Caudal

Juego incremental minimalista en 3D, en el navegador. Construyes una represa, mueves sus ruedas con agua simulada y llegas a iluminar el mundo.

## Modos

Se eligen en el menú de inicio. Con `Esc` o el botón **Menú** vuelves a él, y las dos partidas quedan guardadas.

- **Tranquilo:** mejoras la represa a tu ritmo. Sigue generando energía con el juego cerrado, hasta 8 horas.
- **Crecida:** el río crece solo. Si el agua rebalsa el muro por 10 segundos, se rompe y pierdes.

## Cómo se juega

- Mantén presionado (o la barra espaciadora) para cerrar las compuertas y suelta cuando el embalse se llene.
- Toca las etiquetas para mejorar cada parte de la represa.

La partida se guarda en el navegador.

## Correrlo en tu computador

```bash
python3 -m http.server 8000
```

Después abre http://localhost:8000.

## Publicarlo en Render

New → Static Site, conecta este repositorio, deja vacío **Build Command** y usa `.` como **Publish Directory**.

## Cómo está hecho

JavaScript sin paso de compilación, con [Three.js](https://threejs.org) r160 (licencia MIT) para el 3D y shaders GLSL para el agua.

- `index.html`: el juego completo. Adentro, en este orden: economía, física del agua, escena e interfaz.
- `three.min.js`: Three.js.
