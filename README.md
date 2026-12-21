# Juego Piedra, Papel o Tijera

Dos versiones del mismo juego en Python, pensadas como una progresión de aprendizaje.

## Versiones

| Archivo | Qué muestra |
|---|---|
| `Juegos/Juego_Piedra_Papel_Tijera.py` | Una sola ronda, con lógica directa en el código. Útil para ver condiciones, validación de entrada y `while`. |
| `Juegos/Fn_Juego-Piedra_Papel_Tijera.py` | Misma lógica organizada en funciones. Se juega al mejor de cinco: gana quien llegue primero a 3 victorias. |

## Cómo ejecutar

```bash
cd Juegos
python3 Juego_Piedra_Papel_Tijera.py
# o bien
python3 Fn_Juego-Piedra_Papel_Tijera.py
```

Requiere Python 3. No usa librerías externas, solo `random`.

## Reglas

- Piedra vence a tijera, tijera vence a papel y papel vence a piedra.
- Si ambos eligen lo mismo, hay empate.
- Si escribes una opción no válida, el programa vuelve a pedirla.
