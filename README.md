# devops-robot-demo

## Fase 2

Enclace ejecución correcta: [github.com/dportc01/devops-robot-demo/actions/runs/45606117834/job/139177285058](https://github.com/dportc01/devops-robot-demo/actions/runs/45606117834/job/139177285058)

## Preguntas

### ¿Qué aporta ejecutar las pruebas en GitHub Actions en vez de solo localmente?

Github actions nos permite ejecutar las pruebas dentro de un entorno limpio, es decir sin configuraciones extra que existen localmente. Además en proyectos en grupo, las GitHub actions permiten a todo el grupo observa el resultado de las mismsa y avisa de manera automática en caso de que falle algo.

### ¿Qué sucede cuando un Pull Request contiene un fallo?

Cuando un pull request tiene un fallo se avisa del mismo en la pr y si así esta configurado, se puede la posibilidad de proceder con ese pr hasta que se solucione el fallo.

### ¿Para qué sirve proteger main?

main se trata de la rama principal de nuestro proyecto, es muy conveniente mantener la rama principal de nuestro proyecto limpia y absenta de errores.

### ¿En qué se diferencian CI, Continuous Delivery y Continuous Deployment?

CI es aquella parte que se encarga de automatizar la comprobación del código que se sube al repositorio, como lo son la ejecución de tests. CD se encarga de automatizar el despliegue del código, por ejemplo subiendo los ejecutables de la nueva versión a los releases.

### ¿Es suficiente superar cuatro pruebas para desplegar software en un robot físico? Justifica tu respuesta.

Depende del robot y software, pero no considero que cuatro puebas seán suficientas, es necesario tener pruebas para los errores lógicos del código, pruebas relacionadas con la entrada de los usuarios, pruebas de entorno específicas, pruebas del sistema completo o de integración de partes. Todas estas comprobaciones suelen llevar mucho más que cuatro pruebas.

## Pregunta final

### ¿Qué controles añadirías antes de autorizar un despliegue real en un robot móvil?

Lás pruebas mencionadas anteriormente, además añadiria la necesidad de una aprovación humana para segurar que antes del despliegue se puedan realizar comprobaciones manuales o se puedan hacer pruebas no automatizables como son casos de prueba real supervisados.
