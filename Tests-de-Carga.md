# ¿Cómo se ha comprobado que nuestra web era escalable?

  
***
Una vez se realizó el escalado de nuestro controlador, se pasó a comprobar que la aplicación soportaba cargas elevadas de trabajo y que podía responder a todas estas en un tiempo razonable. Para llevar a cabo esta tarea se ha utilizado Node y en concreto las librerías Axios, un cliente http basado en promises, para realizar las peticiones al endpoint de nuestro servicio y Faker, una librería que permite generar URLs aleatorias.

## ¿Dónde se encuentra el balanceador de carga y cómo probarlo?

Para probar el balanceador de carga se debe instalar Node.js, cualquier versión debería funcionar bien, y se deben instalar los paquetes y con `npm install`. El respositorio donde reside el código de testing se encuentra en el Github del jefe del proyecto, para acceder a este se puede hacer a traves de este [enlace](https://github.com/Feer93/testeadorCarga)