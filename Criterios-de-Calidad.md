Para identificar los escenarios de calidad se seguirá la siguiente estructura:

	1. Fuente del estímulo: quien o que genera el estímulo. 
	2. Estímulo: lo que se quiere llevar a cabo.
	3. Entorno: condiciones dentro de las cuales se presenta el estímulo.
	4. Artefacto: parte del sistema que recibe el estímulo.
	5. Respuesta: actividad que ocurre luego de la llegada del estímulo.
	6. Medida de la Respuesta: criterio para testear el requerimiento.

Escenario de Escalabilidad

El sistema deberá diseñarse de forma que aunque en un inicio el número de usuarios sea bajo, si en un
periodo corto de tiempo aumentasen, la disponibilidad y rendimiento de este no se vea afectado.

	1. Fuente: incremento de usuarios
	2. Estímulo: gran número de visitas o de tráfico
	3. Entorno: Explotación
	4. Artefacto: Servidor Backend, base de datos
	5. Respuesta: Se incrementa la capacidad de proceso del servidor y la base de datos
	6. Medida de la Respuesta: tiempo bajo de respuesta a peticiones por recursos, número de peticiones denegadas por debajo del 5%


Escenario de Rendimiento

EL sistema debe prestar los servicios de forma optima, respondiendo fluidamente al uso por parte del pubico 

	1. Fuente: Usuarios
	2. Estímulo: Uso de funcionalidades en tiempo real
	3. Entorno: Prueba de estrés
	4. Artefacto: Sistema
	5. Respuesta: El sistema se comporta de forma natural y fluida 
	6. Medida de la Respuesta: La información transmita en tiempo real debe ser consistente


Escenario de Autenticación

Los usuarios registrados podrán validar su identidad y disfrutar de los beneficios de su registro en la plataforma. No se verá vulnerada su identidad ni sus datos, siendo estos protegidos en la medida de lo posible por la plataforma.

	1. Fuente: Ciber atacante
	2. Estímulo: Intento de suplantación
	3. Entorno: Pen-testing
	4. Artefacto: Pagina web, servidor y base de datos
	5. Respuesta: Acceso denegado por credenciales incorrectas
	6. Medida de la Respuesta: El número de cuentas vulneradas debe ser cero


Escenario de Autorización:
	
Los usuarios no pueden acceder a funcionalidades restringidas para sus roles o perfiles de usuario

	1. Fuente: Usuarios no privilegiados
	2. Estímulo: Intentar acceder a funciones no permitidas
	3. Entorno: Sistema en entorno productivo
	4. Artefacto: Pagina web y servidor de base de datos
	5. Respuesta: El sistema negará dicha operación indicando el motivo
	6. Medida de la Respuesta: El usuario no debe de haber podido realizar las acciones que quería realizar


Escenario de Adaptabilidad

La pagina web deberá ser visible desde cualquier tipo de explorador de internet y dispositivo que hay en el mercado.

	1. Fuente: Equipos de los usuarios
	2. Estímulo: Acceso a la pagina
	3. Entorno: Explotación
	4. Artefacto: Pagina web
	5. Respuesta: Debe visualizarse todo el contenido desde distintos exploradores y equipos
	6. Medida de la Respuesta: Debe estar probado en diferentes plataformas

Escenario de Usabilidad:
	
Los usuarios tienen una experiencia cómoda al interactuar y navegar por los distintos topicos o artículos de la plataforma. 

	1. Fuente: Usuario
	2. Estímulo: Uso el sistema
	3. Entorno: Sistema en entorno productivo
	4. Artefacto: Sistema
	5. Respuesta: El sistema presentará un estructura simple y fácil de utilizar
	6. Medida de la Respuesta: El sistema debe responder satisfactoriamente a las pruebas de Time Based User Tasks y User Observation with Tasks.


Escenario de Disponibilidad:
	
El sistema deberá facilitar una alta disponibilidad, el portal será accesible el 90% del tiempo, en alguna de esas ocasiones la página no será visible y en otras el servicio será denegado al usuario, pidiéndole que trate de acceder más tarde.

	1. Fuente: Interacción de los usuarios
	2. Estímulo: Interación en la página
	3. Entorno: Explotación
	4. Artefacto: Sistema
	5. Respuesta: Visualización e interacción con el portal o denegación de servicio
	6. Medida de la Respuesta: Tratar de denegar el servicio del Sistema el menor tiempo posible.