# OBRAS: Puerto Libre

Simulador de obras relajante para móvil (vertical) y web, creado por Alejandro (God_Perseida) con ayuda de Muse. Es el módulo de empleo de construcción de un futuro simulador de vida tipo Rio Rise / LIVE RUSSIA: si ese mundo abierto llega, este empleo ya estará hecho.

## Estado

- Prototipo jugable publicado en PlayDrop: https://www.playdrop.ai/@god_perseida/obras-puerto-libre (v1.0.12)
- Código: `prototipo-excavadora/index.html` — un solo HTML autocontenido, canvas 2D con proyección 3D propia, sin dependencias externas.
- Diseño completo: `diseno-simulador-obras.md`
- Assets de Unity disponibles para el salto a Unity: `inventario-assets-unity.md`

## Qué tiene ya

- Excavadora conducible con joystick flotante táctil, movimiento con peso (inercia, balanceo, polvo, marcas de oruga)
- 4 cámaras de simulador: trasera baja, lateral, cenital y cabina
- GPS con minimapa circular, ruta animada y distancia
- Guía «Paco el capataz» con tutorial paso a paso
- Bajar de la máquina y andar a pie
- Taller con mejoras visibles (motor, cazo, garra dorada, máquinas nuevas)
- Trabajos que se desbloquean por nivel: excavar/cargar, transportar tubos, nivelar camino, demolición, cantera de grava y veta de oro
- Contratos, XP y nivel de empresa, música relajante con WebAudio, guardado en localStorage (`obras-puerto-libre`)

## Dirección

- Tono relajante, sin presión de tiempo ni castigos duros. Interfaz en español. Móvil vertical primero.
- Referencias visuales: Bulldozer Master (tycoon) y simuladores de construcción realistas de móvil (cámara, movimiento y tareas).
- Siguiente gran paso: Unity con los assets del inventario (ciudad low-poly, puerto, mercado, taller), manteniendo este prototipo como banco de pruebas del bucle.
- Futuro: integrarlo como empleo en un simulador de vida con otros trabajos (taxista, repartidor, pescador, mecánico) usando el mismo molde de GPS + tareas + niveles.

## Para quien ayude (Gemini u otra IA)

- Lee `diseno-simulador-obras.md` antes de proponer cambios: ahí están las decisiones y la visión.
- El prototipo es un solo archivo: cualquier cambio debe mantenerlo autocontenido y compatible con el guardado existente.
- No romper: GPS, guía Paco, bajar a pie, taller, panel de trabajos, música y guardado.
