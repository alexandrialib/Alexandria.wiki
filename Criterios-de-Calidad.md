Para identificar los escenarios de calidad se seguirá la siguiente estructura:

	1. Fuente del estímulo: quien o que genera el estímulo. 
	2. Estímulo: lo que se quiere llevar a cabo.
	3. Entorno: condiciones dentro de las cuales se presenta el estímulo.
	4. Artefacto: parte del sistema que recibe el estímulo.
	5. Respuesta: actividad que ocurre luego de la llegada del estímulo.
	6. Medida de la Respuesta: criterio para testear el requerimiento.

**En el entorno suponemos que el cliente tiene una conexión superior a los 2 Mb**

El sistema deberá diseñarse de forma que aunque en un inicio el número de usuarios sea bajo, si en un
periodo corto de tiempo aumentasen, la disponibilidad y rendimiento de este no se vea afectado.

	1. Fuente: Usuario del sistema
	2. Estímulo: Navegar en la aplicación
	3. Entorno: Trafico normal (Max. 100 usuarios)
	4. Artefacto: Servidor Backend, base de datos
	5. Respuesta: El usuario no persive una decaida en el rendimiento del servicio
	6. Medida de la Respuesta: tiempo bajo de respuesta a peticiones por recursos (menos de 60 seg), número de peticiones denegadas por debajo del 5%


Escenario de Rendimiento

EL sistema debe prestar los servicios de forma optima, respondiendo fluidamente al uso por parte del púbico 

	1. Fuente: Usuarios del sistema
	2. Estímulo: Uso de funcionalidades en tiempo real
	3. Entorno: Trafico normal en una sesión (Max. 5 usuarios), Trafico normal en la aplicación (Max. 100 usuarios)
	4. Artefacto: Servidor Frontend
	5. Respuesta: El sistema se comporta de forma natural y fluida 
	6. Medida de la Respuesta: La información que se transmita en tiempo real debe ser consistente


Escenario de Autenticación

Los usuarios registrados podrán validar su identidad y disfrutar de los beneficios de su registro en la plataforma. No se verá vulnerada su identidad ni sus datos, siendo estos protegidos en la medida de lo posible por la plataforma.

	1. Fuente: Ciber atacante
	2. Estímulo: Intento de suplantación
	3. Entorno: Aplicación en entorno productivo (despliegue)
	4. Artefacto: Pagina web (login), servidores Backend/Frontend y base de datos
	5. Respuesta: Acceso denegado por credenciales incorrectas
	6. Medida de la Respuesta: El número de cuentas vulneradas debe ser cero


Escenario de Autorización:
	
Los usuarios no pueden acceder a funcionalidades restringidas para sus roles o perfiles de usuario

	1. Fuente: Usuarios con rol de estudiante
	2. Estímulo: Estudiante Intenta agregar un articulo
	3. Entorno: Sistema en entorno de pruebas
	4. Artefacto: API Rest y servidor de base de datos
	5. Respuesta: El sistema negará dicha operación indicando el motivo
	6. Medida de la Respuesta: El usuario no debe de haber podido realizar las acciones que quería realizar


Escenario de Adaptabilidad

La pagina web deberá ser visible desde cualquier tipo de explorador de Internet y dispositivo que hay en el mercado.

	1. Fuente: Equipos de los usuarios
	2. Estímulo: Acceso a la pagina
	3. Entorno: Aplicación en entorno productivo (despliegue)
	4. Artefacto: Pagina web
	5. Respuesta: Debe visualizarse todo el contenido desde distintos exploradores y equipos
	6. Medida de la Respuesta: Debe estar probado en diferentes plataformas

Escenario de Disponibilidad:

**Teniendo en cuenta que el Dyno en Heroku, en la versión gratuita, se apaga si no se usa, no se tiene en cuenta el tiempo inmediatamente posterior a un despliegue (10 minutos después)**
	
El sistema deberá facilitar una alta disponibilidad, el portal será accesible el 90% del tiempo, en alguna de esas ocasiones el servicio será denegado al usuario, pidiéndole que trate de acceder más tarde (fallar con gracia).

	1. Fuente: Interacción de los usuarios con la aplicación
	2. Estímulo: Interacción en la página
	3. Entorno: Pico de tráfico (Max. 300 usuarios)
	4. Artefacto: Servidor Backend
	5. Respuesta: Recurso solicitado o aviso satisfactorio de error (400)
	6. Medida de la Respuesta: El sistema no muestra errores no planeados o manejados al usuario