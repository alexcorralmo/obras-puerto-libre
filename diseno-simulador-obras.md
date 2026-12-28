# Simulador de obras con excavadora — diseño inicial

Fecha: 2026-12-28. Dirección elegida por Alejandro entre las ideas con sus assets de Unity.
Nombre provisional: **OBRAS: Puerto Libre**.

## Corrección importante sobre «Digger»

El asset «Digger - Advanced Operations» de la biblioteca de Alejandro **no es una excavadora**: es un complemento de herramientas para esculpir terreno/cuevas y además requiere «Digger» o «Digger PRO», que no constan en su biblioteca. No se cuenta con él para este juego.

La excavadora puede venir de un asset gratuito de la Unity Asset Store, por ejemplo «Low Poly Heavy Machinery Pack Demo» (incluye 1 excavadora, cono y barrera), verificando antes licencia, rig/partes móviles y compatibilidad URP. Si el modelo no tiene partes separadas (cabina, pluma, brazo, cazo, orugas), se construye el rig por jerarquía o se modela una excavadora simple propia.

## Concepto

Mundo abierto pequeño en una ciudad costera low-poly. El jugador lleva una empresa de obras: acepta contratos por la ciudad, conduce su excavadora hasta la obra, demuele, excava, carga escombros y construye. Con lo ganado compra máquinas mejores, amplía su nave/taller y desbloquea zonas (puerto, mercado, granja, polígono).

Es la fantasía tipo LIVE RUSSIA (ciudad viva, trabajos, dinero, vehículos, progresión) pero con un oficio claro y diferenciador: **la excavadora es la protagonista**.

## Bucle de juego

1. En la nave/taller o en el tablón de contratos eliges un encargo.
2. Conduces la excavadora por la ciudad hasta la zona de obra marcada.
3. Haces el trabajo: demoler, excavar, cargar, nivelar o colocar piezas.
4. Cobras según tiempo, precisión y daños colaterales (1-3 estrellas).
5. Mejoras máquina, compras vehículos y desbloqueas contratos y zonas.

Sesión ideal: contratos de 3-6 minutos, guardado automático, se puede jugar una partida corta en web o móvil.

## Contratos (tipos de trabajo)

- **Demolición:** tirar un edificio viejo hecho de bloques con física, sin dañar los de al lado.
- **Excavación:** cavar la zanja/cimentación marcada y cargar la tierra en el camión.
- **Carga de escombros:** recoger montones y llenar el volquete hasta el objetivo.
- **Nivelación:** allanar un solar empujando tierra a las zonas bajas.
- **Colocación:** mover tuberías, vigas o contenedores a su sitio con el cazo/gancho.
- **Rescate/urgencia:** despejar una calle tras una tormenta, sacar un coche de un hoyo, abrir paso en el puerto.

## Controles (clave del juego)

La excavadora real tiene muchos mandos; el juego debe simplificar sin perder la sensación.

- **Móvil:** joystick izquierdo para orugas (avanzar/girar), botones/deslizadores derechos para girar cabina, pluma, brazo y cazo. Botón grande contextual «excavar/cargar» en modo fácil.
- **PC/web:** teclado para conducir y ratón/teclas para el brazo; cámara orbital con zoom.
- **Modo fácil (por defecto):** ayuda de nivelación, cazo que se llena solo al tocar tierra/escombros, guía visual de dónde descargar.
- **Modo pro (desbloqueable):** control independiente de cada articulación, sin ayudas, más recompensa.

Cámara en tercera persona alejada, con vista cenital suave al trabajar para ver el cazo y el camión.

## Mundo

- Un distrito principal compacto para el MVP: nave/taller, calles, edificios, un solar de obras, gasolinera/garaje.
- Zonas posteriores con assets ya en biblioteca: puerto (Old Sea Port), mercado (Fruit Market), granja (Harvest Garden), taller (Car garage shop).
- Ciudad construida con UN solo pack principal para coherencia visual. Candidatos a probar por rendimiento móvil/web: Demo City (Mobile Friendly), SimplePoly City, Clean Low Poly City.
- Carreteras con EasyRoads3D Free v3 o Low Poly Road Pack; clima con Stylized Weather System; agua con Realistic Water VFX en el puerto.
- Peatones y tráfico simples en fase posterior (City Characters para obreros y peatones). No son necesarios para que el MVP sea divertido.

## Progresión y economía

- Dinero por contrato + reputación de empresa (niveles).
- Mejoras de excavadora: motor, tamaño de cazo, velocidad de giro, pintura/pegatinas.
- Máquinas nuevas a futuro: camión volquete conducible, bulldozer, grúa, rodillo.
- Nave ampliable: más plazas, taller, oficina, tablón de contratos grandes.
- Cosméticos sin ventaja jugable para monetización futura; nada de pagar para ganar.

## Assets de Alejandro que encajan

- Ciudad: Demo City (Mobile Friendly) / SimplePoly City / Clean Low Poly City / Low Poly Mega City (elegir uno).
- Zonas: Old Sea Port, Fruit Market, Harvest Garden, Car garage shop.
- Carreteras/terreno: EasyRoads3D Free v3, Low Poly Road Pack, TerraSplines, Grassy Valley Terrains.
- Vehículos/control: Simple Modular Vehicle Controller, Realistic Car Controller (Free) para coches/camión; Electric Scooter Pack para moverte por la ciudad sin la excavadora.
- Personajes: City Characters (obreros/peatones), UMA 3 si se quiere personalización.
- Ambiente: Stylized Weather System, Zephyr, Realistic Water VFX, VoluSmokeFX (polvo de obra).
- Audio/UI: Free Sound Effects Pack Starter, Footsteps, Game UI & Puzzle Sound Effects, Skill Tree UI para mejoras.

## Lo que falta y hay que resolver

- Modelo de excavadora con partes móviles (gratis en Asset Store o propio).
- Camión volquete y props de obra (conos, barreras, montones de tierra/escombros): parte puede salir del pack demo gratuito y de primitivas propias.
- Sistema de contratos, economía y guardado: programación propia.
- Destrucción: edificios de bloques con física simple y límite de piezas activas para web/móvil.
- Excavación: en el MVP, montones/zanjas como volúmenes con estados (no deformación real del terreno), para rendimiento y simplicidad. Deformación real solo si el prototipo lo pide.
- Multijugador: fuera del MVP. Primero que sea divertido en solitario; cooperativo con amigos como fase posterior.

## MVP (primera versión jugable)

- 1 distrito pequeño + nave/taller.
- 1 excavadora conducible con brazo funcional y modo fácil.
- 6 contratos: 2 de demolición, 2 de carga, 1 de excavación, 1 de colocación.
- Camión volquete que recibe la carga (IA simple o estático).
- Dinero, estrellas, 3 mejoras y guardado local.
- Funciona en Unity para Android y WebGL con la misma escena y controles adaptados.

## Orden de construcción por módulos

1. **Prototipo excavadora:** conducir, girar cabina, mover pluma/brazo/cazo, cámara. En una escena vacía con conos y montones.
2. **Bucle de trabajo:** llenar cazo, descargar en camión, contador de objetivo, cobrar.
3. **Contratos:** tablón, marcadores, temporizador/estrellas, 6 encargos.
4. **Ciudad:** distrito con el pack elegido, nave/taller, calles y zonas de obra.
5. **Economía y guardado:** dinero, mejoras, progreso persistente.
6. **Pulido:** polvo, sonidos, clima, peatones/tráfico simples, tutorial corto.

Cada módulo se prueba antes de pasar al siguiente. No construir la ciudad entera antes de comprobar que manejar la excavadora es divertido.

## Actualización 2026-12-28 (feedback de Alejandro)

- La primera vista del prototipo en PlayDrop era incómoda y no se percibía el 3D (cámara cenital, edificios tapando la obra, HUD solapado en vertical). Corregido en v1.0.1: cámara más baja y cercana que sigue a la excavadora, edificios más bajos y lejos, solar visible y HUD bajo los botones de PlayDrop.
- A Alejandro la idea le parece **relajante**: ese es el tono a cuidar (sin presión de tiempo ni castigos duros).
- Monetización/progresión que propuso: empezar con una máquina sencilla y comprar máquinas nuevas o mejoras: más almacenamiento (cazo grande), nueva garra, más velocidad. Implementado en el prototipo como taller 🔧 con saldo guardado en el dispositivo: motor (velocidad), cazo grande (capacidad por viaje), garra reforzada (excava más rápido y paga más) y 2 máquinas nuevas (estándar y PRO, más grandes, rápidas y con más capacidad). En la versión final, monetización con cosméticos/boosters opcionales, sin pagar para ganar.

## Mejora brutal v1.0.7 (2026-12-28, feedback de Alejandro)

Alejandro aprobó la v1.0.6 («muchísimo mejor») y pidió que pareciera juego terminado, aunque tardara ~1 hora. Publicado en el mismo enlace de PlayDrop (gameId 172699):

- **GPS de simulador**: minimapa con solar, cantera, calle, montones por material, camión, taller, puerta de cantera, flecha de posición/orientación, ruta naranja animada al objetivo y distancia en metros; tocarlo lo amplía.
- **Guía Paco el capataz**: tutorial paso a paso con bocadillos que avanza al hacer cada acción (conducir, excavar, vender, taller, bajar a pie, zonas), saltable y repetible desde inicio y taller. Paco también está en el mapa junto al taller saludando.
- **Salir de la máquina y andar**: botón BAJAR/SUBIR (tecla C en PC), personaje 3D con chaleco y casco que camina con balanceo de brazos/piernas, cámara que le sigue; para subir hay que acercarse a la máquina.
- **Mejoras visibles y que se notan**: tubos de escape por nivel de motor (+polvo al conducir), cazo más grande por almacenamiento, dientes dorados crecientes por garra, baliza giratoria y focos, máquinas más grandes y de otro color.
- **Contratos encadenados**: cada contrato pide más cargas (5→12), bonus al completar, XP y nivel de empresa, barra de progreso en el HUD.
- **Ciudad viva**: tráfico de coches por la calle, peatones por la acera y atardecer cíclico suave.
- Pantalla de inicio pulida con saldo, máquina y nivel; guardado compatible (se conservan banco, mejoras y zonas; se añaden contract/xp/tutorialDone).
- Verificado con node --check y prueba lógica con stubs DOM: carga del guardado de Alejandro (3540 €, estándar, motor 2, cantera), excavar/descargar automático, bajar/andar/subir, taller y minimapa sin errores. Pendiente su prueba visual en el móvil.

## v1.0.8 (2026-12-28): plantilla costera sin gastar créditos

Alejandro probó la versión generada por la IA de PlayDrop Studio («Coastal Excavator Tycoon»), le gustó su aspecto de pueblo costero, pero Studio alcanzó el límite diario y pide pagar: se mejoró nuestro juego nosotros, sin créditos.

- **Aspecto costero**: mar con olas animadas, playa, palmeras, barcos de vela, sol, tejados de colores variados, montones cónicos suaves (menos voxel), trazo de polígonos más suave.
- **Conducción más agradable**: entrada filtrada con zona muerta y curva suave, joystick con más recorrido, giro progresivo según velocidad.
- **Trabajos que se desbloquean poco a poco**: panel 📋 con 6 trabajos (Primeras cargas, Contratos del pueblo, Cantera de grava, Obra grande, Veta de oro, Empresa PRO), con bloqueados por nivel, en curso y hechos. Accesible desde HUD y menú principal.
- **Nivel visible y con recompensa**: barra de XP en el HUD; al subir de nivel, bonus en dinero, confeti y aviso.
- Menú principal con botones Trabajos/Taller/Paco. Guardado compatible verificado (3540 € y mejoras conservadas), excavar/vender, bajar/subir, taller, trabajos y GPS probados con stubs DOM. Publicado v1.0.8 en el mismo enlace; pendiente su prueba visual.

## v1.0.9 (2026-12-28): presentación como la plantilla de PlayDrop, sin créditos

Alejandro comparó la v1.0.8 con «Coastal Excavator Tycoon» (generado por PlayDrop Studio y eliminado a petición suya) y señaló que el otro tenía otro ángulo, era más realista y tenía música e inicio: faltaban muchas cosas. Mejora de presentación hecha por nosotros, sin usar Studio ni gastar créditos:

- **Cámara tercera persona baja** detrás y cerca de la excavadora (altura ~6,6 frente a 30 de la vista anterior), que sigue el giro de la máquina con suavidad y retraso; a pie se acerca. Conducción con joystick relativa a la cámara (referencia fijada al empezar a arrastrar) y teclado tipo vehículo (W acelera, S frena/marcha atrás, A/D giran).
- **Aspecto más pulido**: cielo con degradado, sol con halo, nubes a la deriva, colinas lejanas, niebla atmosférica por distancia y viñeta cálida; mar con brillo animado y espuma, barcos con vela sombreada y estela; casas con tejado a dos aguas, ventanas en las cuatro caras, puerta, toldo y chimenea; palmeras con hojas caídas en triángulos y cocos; árboles redondeados; sombras suaves en dos capas desplazadas según el sol.
- **Excavadora detallada**: orugas con ruedas guía, zapatas y bujes; contrapeso por capas, rejillas y franja lateral; cabina con marco, cristal con brillo y espejo; hidráulicos plateados, bulones de articulación y cazo curvado en tres tramos. Camión y coches también detallados (nervios de caja, faros, espejos, baliza).
- **Música relajante** generada con WebAudio sin archivos (progresión Do maj7–La m7–Fa maj7–Sol 6 con bajo, colchón y melodía), arranque tras el primer toque, botón de silencio en HUD, menú y taller; sonido de motor diésel suave que sigue a la velocidad y a la excavación.
- **Inicio como el suyo**: menú principal sobre la escena costera con la excavadora de escaparate en órbita lenta, tarjeta translúcida abajo, título, saldo/máquina/nivel y botones Jugar, Garaje, Zonas (nuevo panel con solar, cantera, veta de oro y puerto próximamente), Trabajos y Paco. HUD oculto en el menú.
- Se mantiene todo: GPS con ruta, guía Paco, bajar a pie, taller con mejoras visibles, trabajos por nivel, cantera/oro, contratos/XP y guardado compatible (verificado con perfil de 3540 € y mejoras: conservado; excavar/vender, bajar/subir, taller, trabajos, zonas y música probados con stubs DOM y AudioContext simulado; cámara comprobada detrás y baja). Polígonos por frame: 2290 frente a 3451 de la v1.0.8.
- Publicado v1.0.9 en el mismo enlace de PlayDrop (gameId 172699, público). Pendiente su prueba visual y de sonido en el móvil: ángulo, aspecto, música e inicio.

## Visión a futuro (Alejandro, 2026-12-28)
Si en el futuro se crea un simulador de vida tipo Rio Rise / LIVE RUSSIA, el trabajo de obrero/construcción sería uno de los empleos principales y ya estaría hecho: este simulador de obras es ese módulo (excavadora, tareas, niveles, GPS, bajar a pie), reutilizable dentro del mundo abierto con otros empleos (taxista, repartidor, pescador, mecánico).

## v1.1.0 preparada (2026-12-28): realismo de simulador — pendiente de publicar

Alejandro pasó capturas de simuladores de construcción realistas de móvil y dijo que falta «la experiencia de realismo en cámara, movimiento y tareas». Implementado en el código local (`prototipo-excavadora/index.html`, copia de la v1.0.9 en `index-v1.0.9-backup.html`), sin gastar créditos:

- **Cámaras de simulador** con botón 📷 (tecla V en PC): trasera baja, lateral, cenital GPS y cabina (se ve el brazo y la obra, cuerpo oculto), transiciones suaves por interpolación, vibración ligera al conducir/excavar y FOV que se abre con la velocidad.
- **Movimiento con peso**: inercia (aceleración/frenada progresivas), giro más lento a velocidad, balanceo de cabina al girar, brazo con retraso por inercia, polvo y marcas de oruga persistentes en el suelo.
- **Tareas nuevas desbloqueables por nivel** en el panel de trabajos: transportar tubos de hormigón con la garra a la zona azul (nivel 2, 180 €/tubo, GPS a la zona), nivelar un tramo de camino pasando por encima con progreso visible tierra→asfalto (nivel 3, 600 €) y demoler una pila de bloques empujándola con física simple (nivel 3, 450 €). Se repiten con nuevas tandas.
- **Ambiente de obra**: grúa torre con carga balanceándose, andamio, bobinas de cable, tubos apilados, obreros (uno con pala, otro señalando, otro con carretilla) y camión de reparto que circula por la calle.
- **HUD de simulador**: minimapa circular tipo GPS de coche, velocímetro redondo en km/h y botones redondos oscuros.
- Se mantiene todo: GPS con ruta, Paco, bajar a pie, taller/mejoras visibles, trabajos por nivel, cantera/oro, música, menú inicio y guardado compatible (se añade `tasks` al guardado sin borrar banco/mejoras).
- Verificado: `node --check` OK y prueba lógica con stubs DOM con perfil de Alejandro (3540 €, estándar, motor 2, cazo 1, garra 1, cantera): guardado conservado, excavar/descargar, 4 cámaras, tubo agarrado y entregado (+180 €), camino nivelado (+600 €), pila demolida (+450 €), bajar/subir, taller y trabajos sin errores.
- **Publicación pendiente**: `upload_game` devolvió `version_limit_reached` (hay 10 versiones retenidas, 1.0.0–1.0.9, plan BASIC). La vía de catálogo con versión explícita 1.1.0 quedó preparada pero no completada porque el resultado de esa herramienta no pasó una comprobación de seguridad y no se siguieron sus pasos. Pendiente decidir: liberar/borrar versiones antiguas en PlayDrop o completar la subida 1.1.0 con aprobación de Alejandro. El enlace público sigue mostrando la v1.0.9.

## Ajustes de usabilidad del issue #1 (2026-12-28)

- Corregido el joystick flotante: vuelve a anclarse a la posición tocada y captura el puntero hasta soltarlo, incluso si el arrastre sale del canvas.
- Separados los avisos del objetivo, minimapa y GPS; el minimapa ampliado reduce su tamaño para dejar espacio a la información GPS y los avisos. El joystick fijo queda por encima de los botones inferiores.
- Verificado en navegador a 360×667 y 390×844: arrastre y liberación del joystick, minimapa normal/ampliado y ausencia de solapes entre avisos, GPS, objetivo y controles.
- Perfil anterior sin el campo `tasks` conserva saldo (3.540 €), máquina y mejoras; las tareas nuevas reciben sus valores iniciales. Excavación y descarga con cazo grande completan 2 cargas y suman 300 €, persistidos en localStorage; las cuatro cámaras completan el ciclo.

## Pulido v1.0.13 (2026-12-28): revisión de código

Revisión a fondo del prototipo mientras Alejandro conecta Gemini con el repo de GitHub (`alexcorralmo/obras-puerto-libre`, privado):

- **HUD móvil sin solapes**: la fila superior (cargas, dinero y 5 botones) desbordaba en vertical; ahora el objetivo va en segunda fila a todo ancho, botones más pequeños, y minimapa/GPS/mensaje recolocados sin taparse (también con el GPS ampliado). La burbuja de Paco ya no tapa el velocímetro.
- **Montones que se reponen**: un contrato de hasta 12 cargas podía quedarse sin material si la cantera estaba cerrada (solo 11 de tierra); ahora cada montón agotado se repone con material nuevo.
- **Guardado validado** al cargar (banco, máquina, mejoras, contrato, XP y zonas con límites): un guardado corrupto ya no rompe el juego; saldo intacto en la prueba con su perfil (3.540 €).
- **Rendimiento**: polígonos fuera de pantalla descartados, edificios lejanos sin generar, minimapa a ~10 fps en vez de cada frame, velocímetro solo cuando cambia, topes de partículas y marcas de oruga.
- Objetivo contextual al transportar tubos, dinero con formato español, sin menú contextual al mantener pulsado y guardado al ocultar la pestaña.
- Verificado: `node --check` y prueba con stubs DOM (guardado conservado, excavar/descargar +300 € con cazo grande, 4 cámaras, taller, trabajos, bajar/subir y dibujo sin errores).

## Monetización PlayDrop (v1.1.0, 2026-12-28)
Alejandro pidió anuncios y venta por créditos en este juego (a diferencia de Ronda Cero). Implementado con SDK PlayDrop (requiere subida por paquete con catálogo; la vía HTML simple lo rechaza):
- Anuncio recompensado opcional «📺 Ver anuncio: +500 €», solo visible si load() devuelve ready; recompensa solo si completed.
- Interstitial como mucho 1 cada 3 contratos y 3 minutos, solo al completar contrato, nunca al abrir ni en mitad de tarea.
- Tienda por créditos en el taller: pack 5.000 € del juego (consumible, 50 créditos), excavadora dorada visible (entitlement, 100 créditos) y quitar anuncios (entitlement, 150 créditos; desactiva interstitiales, el recompensado opcional se queda). Entitlements restaurados al arrancar vía receipts.
- Sin SDK (fuera de PlayDrop) el juego funciona igual y la tienda avisa. Créditos = moneda de PlayDrop, no euros; creador 50% compras según guía oficial.
