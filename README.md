# Time Weaver

Recorre la telaraña del tiempo, recluta héroes, combina elementos y vence a la Araña del Tiempo.

## Cómo jugar

Abre `index.html` en un navegador y toca la pantalla para activar el sonido. Conserva la carpeta `audio` junto al HTML. También funciona en un servidor estático. El audio funciona sin conexión. Si las fuentes web no están disponibles, el navegador utiliza las fuentes locales.

El botón de los tres deslizadores abre los controles de música, efectos y silencio. Está en la portada, en el menú del mapa y en combate. Puedes silenciar el juego durante una pelea sin cambiar el volumen elegido. El navegador recuerda los dos niveles. El silencio se guarda con el perfil.

## Audio integrado

- Hay 46 pistas musicales, 349 efectos contando variantes y 10 ambientes. Los archivos comprimidos se leen en Web Audio y empiezan a cargarse por escena tras la primera interacción.
- El indicador de daño añade un golpe seco cuando se pierde vida. Es más grave si el golpe llega a tu equipo. Los impactos simultáneos suenan una sola vez.
- El ataque básico de la maga cambia con su fase. Orbe mágico, Rayo arcano y Punto cero tienen tres variantes cada uno.
- La Araña del Tiempo chilla al lanzar el alarido de su entrada. En Lluvia de meteoros, la explosión suena cuando la roca final toca el suelo. Ambos efectos siguen la animación a las tres velocidades.
- Cada pareja de mapa y pelea comparte una interpretación de 60 segundos. Al cambiar la intensidad, el nuevo arreglo entra en la misma posición. Los bucles se codificaron con 240 ms de margen a cada lado para conservar la continuidad.
- Las versiones de las cinemáticas a ×2 y ×3 tienen montajes independientes. Al saltar la secuencia, el efecto se desvanece.
- El selector `twScene()` elige la música. `twPlay()` dispara un efecto y `twSting()` da prioridad musical a la victoria o derrota. Los efectos cortos tienen límites de simultaneidad y las variaciones automáticas evitan la repetición inmediata.
- `audio/banco.js` contiene los archivos más frecuentes, la duración de cada pista y el índice de grupos. `audio/fx_*.js` reúne familias de efectos. Las demás pistas se cargan de forma individual. Para copiar la edición jugable basta con conservar el HTML y toda la carpeta `audio` en la misma ubicación relativa.

Versión 1.03. La edición con música conserva las partidas de las versiones anteriores. El navegador guarda las partidas por ubicación. Abrir la copia local puede mostrar un perfil distinto del de la web.
