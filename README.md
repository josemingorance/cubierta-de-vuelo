# Cubierta de vuelo

Simulador arcade de portaaviones visto desde arriba, para un jugador contra la máquina. Despegas de tu cubierta, bombardeas al portaaviones rival, esquivas su antiaérea y vuelves para apontar.

**Jugar:** https://josemingorance.github.io/cubierta-de-vuelo/

## Mandos

| Tecla | Acción |
| --- | --- |
| `←` `→` (o `A` `D`) | Girar |
| `↑` `↓` (o `W` `S`) | Motor. Con el gancho abajo, subir y bajar |
| `Espacio` | Cañón |
| `X` | Bomba |
| `G` | Gancho |
| `P` · `H` | Pausa · Hangar |

En pantallas táctiles o estrechas aparecen los mismos mandos como botones.

## El apontaje

- Llega por la popa de tu portaaviones, frena y baja el gancho a unos 550 m del cable 3.
- Mantén la bola centrada con `↑` `↓` y el avión en el eje con `←` `→`.
- El cable 3 es el apontaje perfecto. Si te pasas de largo, motor y otra vuelta.
- Torcido, corto o sin combustible pierdes el avión. Tres aviones perdidos, o tu portaaviones hundido, y termina la misión.

## Detalles

- Es un único archivo, `index.html`, sin dependencias ni compilación. Se puede abrir directamente en cualquier navegador.
- El progreso (caja, mejoras y mejor misión) se guarda solo en tu navegador, con `localStorage`. El juego no envía datos a ningún servidor.
- Las tipografías se cargan desde Google Fonts. Sin conexión se usan las del sistema.

No se ha elegido licencia para este repositorio.
