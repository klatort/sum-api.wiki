# Bienvenido al interfaz del API SUM!

Este proyecto ha sido creado con el fin de poder manejar el SUM de manera programática y para tener una más fácil integración con los servicios del SUM.
Actualmente solo se estará agregando/documentando los endpoints llamados por la aplicación de portal UNMSM con una capa extra de seguridad a los servicios (WIP)

## Explicación breve:

Ya que resulta beneficioso para la comunidad sanmarquina el uso de software propio, resulta apropiado tener un único punto de encuentro para centralización de los datos que se manejan entre aplicaciones. Además, como estudiantes de la facultad de sistemas, al haber muchas ideas que quedan sin resultados debido a la dificultad al acceso/integración de los datos de los propios alumnos para servicios de la misma universidad, resulta beneficioso brindar más herramientas para que ellos puedan realizar mejores integraciones e incluso mejorar los sistemas ya establecidos dentro de la universidad. Cabe resaltar que este proyecto está siendo realizado con fines académicos y mejorar la calidad de infraestructura interna de la universidad.

### ¿Cómo es que se da a conocer estas maneras de interactuar con los sistemas del SUM?

Gracias a que contamos con servicios expuestos, se han manejado técnicas de webcrawling y mitm para descubrir los endpoints y documentarlos de manera apropiada con el fin de cumplir lo antes ya mencionado. No se está realizando ninguna actividad maliciosa, simplemente se está creando una interfaz extendida a los servicios que ya existen de manera normal, por lo cual toda vulnerabilidad que se pueda encontrar en el sistema es propio del sistema y esta interfaz va a tratar de mitigar.

### ¿Por qué hacer todo esto?

La idea nació de la necesidad de realización de proyectos de cursos o internos entre alumnos. Si bien ya se han hecho de diversas maneras, resulta conveniente unificar estos progresos y darles lineamientos para una mayor consistencia y apertura a los nuevos alumnos que puedan venir y no tengan que reinventar la rueda.

## Guía Rápida

Esta API estará expuesta como cualquier otra que podría encontrarse en internet. Oficialmente será hosteada en redes internas de la universidad por medio del siguiente subdominio: (WIP), pero cualquiera puede hostearla de manera personalizada.