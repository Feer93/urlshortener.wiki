# ¿Cómo se ha comprobado que nuestra web era escalable?
  
Una vez se realizó el escalado de nuestro controlador, se pasó a comprobar que la aplicación soportaba cargas elevadas de trabajo y que podía responder a todas estas en un tiempo razonable. Para llevar a cabo esta tarea se ha utilizado Node y en concreto las librerías Axios, un cliente http basado en promises, para realizar las peticiones al endpoint de nuestro servicio y Faker, una librería que permite generar URLs aleatorias. Para una carga de trabajo de 5/6 peticiones por segundo, el controlador que se encarga de acortar las URLs devuelve la URL acortada al cliente en una media de 5 milisegundos.

# ¿Dónde se encuentra el balanceador de carga y cómo probarlo?

Para probar el balanceador de carga se debe instalar Node.js, cualquier versión debería funcionar bien, y se deben instalar los paquetes y con `npm install`. El respositorio donde reside el código de testing se encuentra en el Github del jefe del proyecto, para acceder a este se puede hacer a traves de este [enlace](https://github.com/Feer93/testeadorCarga).

1. Para probarlo se debe clonar el repositorio en tu maquina: `git clone https://github.com/Feer93/testeadorCarga.git`
2. Se debe instalar Node.js si este no está instalado.
3. Ejecutar `npm install`.
4. Ejecutar el proyecto de arcotador, para ello `./gradlew :app:bootrun`
5. Ejecutar `npm start`

## Alternativas
Si no se desea ejecutar el código, se dispone de un vídeo de prueba, en el que se muestra desde la perspectiva de cliente cómo recibe las peticiones y en cuanto tiempo [Vídeo de ejemplo actuando como cliente](https://www.youtube.com/watch?v=6e8irT_boDk).
