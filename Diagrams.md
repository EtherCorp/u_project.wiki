1. [Technology architecture diagram](#technology-architecture-diagram)
1. [Sequence diagram](#sequence-diagram)
1. [Relational model](#relational-model)

## Technology Architecture Diagram
To ensure that the system meets the needs of users, a technology architecture diagram is generated, which seeks to represent the operation and interaction between different technologies to be used in the development, clarifying the handling of the load and flows of the data, that will realize the system.

![Technology Architecture Diagram](img/TechDiagram.png)

(Existen dos grandes flujos de información:
- Arriba se ve el flujo visible de información, en el cual se presenta/recolecta la información al/desde el usuario. Se ocupa react para el frontend, un servidor hecho en RoR el cual contiene una capa de API y una serie de módulos los cuales se conectan a una base de datos para procesar las consultas. En producción, este servidor estará montado sobre docker para manejar la gran cantidad de peticiones y asegurar disponibilidad del servicio.
- Abajo se ve el flujo de obtención de información, el cual se encarga de escuchar/obtener la información desde los sistemas de los diferentes centros médicos. Lo primero que hace es guardar la petición en una base de datos protegernos de posibles pérdidas de información (la api estará en docker para asegurar disponibilidad). Luego la petición se encola en un servidor de transformación y carga hecho en RoR, el cual es el encargado de transformar los datos heterogéneos de los centros médicos (usando un transformador/driver correspondiente a cada fuente) y los guarda en la base de datos del sistema, terminando con un soft-delete de los datos de las request en bruto
- Por último en la capa de base de datos, tendremos 4 servidores: uno para las raw request, uno para el ámbito relacional, uno para guardar documentos/exámenes, y finalmente un servidor para guardar imágenes y archivos.
)

### Our Stack:
* Front-end
  * React
* Back-end
  * Ruby on Rails
* BD
  * PostgreSQL
  * MongoDB
* Architecture Support
  * Docker


## Sequence Diagrams
### Authorization Sequence
![Authorization Sequence - Patient Side](img/AuthorizationSequence-PatientSide.png)
(Por el lado del paciente:
- El paciente ya estando dentro de la plataforma, genera una “clave única” la cual dura unos pocos segundos y sirve para conectar al paciente con el profesional, de forma que este último pueda ver sus datos médicos.
- Detalle: También se hace un registro en la base de datos de la creación de la clave(incluyendo el timestamp de creación)
)

![Authorization Sequence - Professional Side](img/AuthorizationSequence-HealthProfessionalSide.png)
(Por el lado del profesional:
- El profesional ingresa el código generado por el paciente, y si este hace “match”, se genera un token el cual determina que puede ver el profesional y durante cuánto tiempo (validez predeterminada 24hrs), de acuerdo a esto se actualiza el registro de autorización con un timestamp indicando la hora en que fue accedido el código. (La idea es tener en la BD en la tabla authorizations un campo que sea el timestamp de cuando fue accedido, si este es “null” significa que aún no ha sido accedido.)
- Luego, opcionalmente, el profesional puede crear una nueva consulta, después cuando ésta termine puede subir datos, diagnósticos y toda la información nueva que determine conveniente.
)

### Data Collection Secuence
Este diagrama se debe volver a hacer por un typo en el titulo
![Data Collection Sequence](img/CollectorSequence.png)



## Relational Model
