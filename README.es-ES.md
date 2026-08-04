

# ¡Hungry Shark! 🦈

¡Un juego 2D sencillo imaginado, gestionado y probado por mi hija de 5 años! Programado (por mí) en TypeScript y React.

Puedes jugarlo aquí: https://hungry-shark.now.sh

## ¿Por qué?

Como la mayor parte del mundo, estamos en cuarentena debido al COVID-19. Trabajo desde casa y mi hija comenzó a mostrar un gran interés por mi trabajo diario como ingeniera de software. El editor de código colorido y las pruebas unitarias que parpadeaban le parecieron muy intrigantes. Al intentar responder a todas sus preguntas sobre lo que estaba haciendo, me di cuenta de que sería más fácil explicárselo involucrándola.

¡Hagamos un juego juntos!

## El trabajo en equipo hace que el sueño se haga realidad

Mi hija está de acuerdo: formamos un buen equipo. Actuó como propietaria del producto, diseñadora de juegos e ingeniera de control de calidad. Yo fui la programadora. Me sentaba a programar en mi portátil mientras ella sostenía mi iPhone (conectado a mi localhost) y probaba cada cambio que iba haciendo.

Hablamos sobre cada paso y lo que haríamos a continuación. Fue interesante ver cómo crecía su comprensión. También tuvo que aprender un poco de paciencia: "¿Por qué no podemos hacer todo el juego de una vez?!". Porque primero tenemos que dibujar un poco de agua... luego un tiburón... entonces podemos hacer que el tiburón se mueva... luego necesitamos unos peces... Paso a paso, cariño.

## ¿De dónde vino Hungry Shark?

El punto de partida para este juego fue una lista de caracteres emoji de Apple. No sé nada sobre la creación de gráficos para juegos, pero pensé que el universo de los emojis es una fuente de arte bastante rica y de fácil acceso.

Inicialmente, mi hija se sintió atraída por la oruga. El juego iba a ser Hungry Caterpillar, pero cuando vio el tiburón, cambiamos de rumbo bruscamente.

## ¿Qué sigue para Hungry Shark?

Hay algunos errores y solicitudes de funciones de los que somos conscientes...

- ¿Podría moverse el tiburón de forma más fluida?
- Pulsar los botones es un poco entrecortado en los teléfonos móviles (el control con teclado físico funciona mucho mejor)
- ¿Podrían los diferentes animales valer diferentes puntos?
- ¿Podría haber algo que el tiburón necesite evitar?

Es posible que volvamos y hagamos algunas de estas mejoras, pero es más probable que simplemente pasemos a nuestro próximo juego.

## ¿Qué harás en tu próximo proyecto?

Estamos muy contentos con el resultado de Hungry Shark. La próxima vez vamos a intentar:

- una idea diferente para un juego en 2D
- planificar nuestro proyecto con un tablero kanban y notas adhesivas
- escribir pruebas automatizadas juntos

## Espera, ¿por qué añadiste Google Analytics?

A mi hija le interesaba mucho el hecho de que sus amigos y familiares, e incluso personas que no conoce, pudieran jugar a su juego. "Pero, ¿cómo sabremos si lo jugaron?" Fue una buena oportunidad para enseñarle el concepto de que, con el software, realmente puedes medir y observar lo que hacen tus usuarios.

## Espera, ¿por qué esta es una aplicación de React renderizada en el servidor?

Simplemente ignóralo. Este juego comenzó su vida en un [Codesandbox](https://codesandbox.io/s/hungry-shark-6h28v). Cuando quisimos compartirlo con amigos y familiares, simplemente lo metí en una plantilla [NextJS](https://nextjs.org/) porque es con lo que he estado experimentando últimamente. No nos importaba la elección tecnológica; solo queríamos crear un juego simple lo más rápido posible.

También significaba que desplegar esto con [now.sh de Zeit](https://zeit.co/home) era un comando de una sola línea.

La próxima vez podríamos probar algo más adecuado para juegos (HTML5 canvas o algún framework de juegos). O simplemente podríamos usar lo que ya conocemos.

## ¿Qué otras cosas (técnicas) aprendiste?

### Texto 'emoji' vs imágenes

Los caracteres emoji se renderizan rápidamente, pero varían de un dispositivo a otro y es más difícil tener confianza en sus dimensiones exactas. Pasé de renderizar emojis a tomar archivos `.png` de los emojis y renderizar imágenes.

### Importancia de la prop `key` de React

Cambiar de texto emoji a imágenes hizo que todo se ralentizara y las imágenes parpadeaban visiblemente en cada tick del juego. Esto se debía a que las imágenes se volvían a renderizar cada vez. Al crear un ID único para cada criatura y usarlo como la prop `key`, evité que los personajes se renderizaran innecesariamente.

La siguiente optimización habría sido usar un sprite de imágenes (en lugar de múltiples imágenes), pero esto no pareció necesario para este juego.

### Animaciones CSS / React tiene sus limitaciones...

El enfoque simplista de una cuadrícula fija de `div`s nos permitió estar en marcha muy rápido con un juego jugable, lo cual es muy importante cuando se trabaja con una niña de 5 años. Sin embargo, sí limitó la fluidez del juego. Me gustaría probar un enfoque diferente la próxima vez.

### Pulsar los controles del juego en iOS Safari no es para lo que está diseñado

Al pulsar furiosamente los controles en una pantalla táctil, la ventana gráfica puede saltar por todos lados, puedes hacer zoom accidentalmente y simplemente no es muy receptivo. Definitivamente hay mejores formas de controlar un juego móvil.

Estas líneas de CSS ayudaron un poco y probablemente las usaría de nuevo:

```css
* {
  touch-action: manipulation !important;
  -webkit-touch-callout: none !important;
  user-select: none !important;
}
```

### TypeScript ayudó

Al intentar avanzar rápido, TypeScript ayudó a evitar errores simples de tipo `undefined`. Tenía tipos para todos los `GameState` y `Action`s, lo que significaba que podía tener autocompletado y moverme rápido sin tener que verificar qué valores/cadenas había usado.

Podría probar un enfoque o framework de diseño de juegos diferente, pero probablemente me quedaré con TypeScript.

### Habría debido escribir pruebas para la lógica del juego

Para un juego tan simple, no había mucha lógica en absoluto. Pero la complejidad sí aumentó. Al final, estaba intentando agregar una función (para dar feedback visual cuando se come a una criatura) y seguía provocando regresiones. Al final abandoné esa función a favor de publicar el juego (y mantener el interés de mi hija).

De hecho, disfruté escribir la lógica como un hook `useReducer` de React. Estas son funciones puras que serían fáciles de probar. Para el próximo proyecto voy a intentar desarrollar la lógica del juego impulsada por pruebas (TDD).

## Gracias por leer

¡Esperamos que [disfrutes Hungry Shark](https://hungry-shark.now.sh)!
