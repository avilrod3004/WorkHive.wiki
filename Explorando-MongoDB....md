![](https://jarroba.com/wp-content/uploads/2014/07/MEAN_arquitectura_jarroba.png)

MongoDB tiene una arquitectura de esquema dinámico que funciona con almacenamiento y datos no estructurados. Como los datos se almacenan en documentos flexibles similares a JSON, el esquema de la base de datos no tiene que estar predefinido y se pueden modificar dinámicamente sin causar tiempo de inactividad. 

Usa un formato de almacenamiento de documentos llamado BSON, que es una forma binaria de JSON (JavaScript Object Notation o notación de objetos de JavaScript) que puede acomodar más tipos de datos. Almacena objetos de datos en colecciones, que son conjuntos de documentos equivalentes a tablas en una base de datos relacional. Los documentos consisten en pares clave-valor.

👍 ## Las tres ventajas principales de MongoDB

### Flexibilidad
Los objetos en una colección pueden tener diferentes conjuntos de campos, y casi cualquier tipo de estructura de datos se puede modelar y manipular.

### Fragmentación
La fragmentación (sharding) en MongoDB es una técnica de escalado horizontal que permite distribuir grandes conjuntos de datos entre múltiples servidores o "fragmentos" (shards). Esto ayuda a manejar cargas de trabajo crecientes y mejorar el rendimiento de la base de datos.

**Pasos de fragmentación:**
- **División de datos:** divide las colecciones grandes en conjuntos de datos más pequeños llamados "chunks" o trozos.
- **Distribución:** Estos trozos se distribuyen entre varios servidores (shards).
- **Balanceo de carga:** Las operaciones de lectura y escritura se distribuyen entre los fragmentos.

Esto proporciona una alta disponibilidad, ya que si un fragmento falla puede seguir funcionando con los fragmentos restantes, y escalabilidad a la hora de aumentar la capacidad de almacenamiento y procesamiento sin comprometer el rendimiento.

### Mayor Rendimiento
MongoDB almacena los datos en RAM para poder acceder más rápidamente a ellos y conseguir un mayor rendimiento al ejecutar consultas. Así recopila los datos directamente de la RAM en lugar del disco duro, lo que hace que la lectura y escritura de datos sea más rápida.

Utiliza un sistema sofisticado para determinar qué datos se consultan con más frecuencia:

- **Monitoreo de acceso:** 

  El sistema rastrea constantemente qué datos se están accediendo y con qué frecuencia.
  - **Algoritmo LRU (Least Recently Used):** Utiliza este algoritmo para decidir qué datos mantener en memoria y cuáles expulsar cuando el espacio es limitado.
  - **Análisis de patrones:** El sistema analiza continuamente los patrones de acceso a los datos para optimizar el rendimiento.
  - **Adaptación dinámica:** La gestión de memoria se ajusta automáticamente según cambian los patrones de uso de la base de datos.
  
**Working Set:**

Por consecuencia, MongoDB mantiene un "conjunto de trabajo" en RAM que contiene los datos e índices más utilizados.

👩‍💻 ## Ejemplos de consultas de MongoDB

MongoDB utiliza MongoDB Query Language (MQL) para manejar datos de la base de datos. Es fácil de usar y funciona de manera similar a SQL con operaciones CRUD para crear, leer, actualizar y eliminar documentos. Los nombres de las funciones siguen la sintaxis:

`<database>.<collection_name>. <operation>.`

A continuación se muestran tres ejemplos prácticos:
- **INSERT:** Crear o insertar un nuevo documento en una colección. Si la colección no existe, se creará una nueva colección.

       inserta un documento en una colección -> `db.collection.insertOne()` 


       inserta varios documentos en una colección a la vez -> `db.collection.insertMany()` 

Así es como se ve la inserción de un documento en la colección de los usuarios:

        ```
        db.users.insertOne (
        {
          firstname: “Marta”,
          lastname: “Sánchez”
          Rol: “Admin”
        }
        ```

- **FIND:** Esto consulta una colección de documentos. Se pueden aplicar criterios y filtros de consulta para encontrar documentos específicos.

        `db.collection.find()`

El siguiente código encuentra todos los documentos en la colección de los usuarios:

        `db.users.find()`

- **UPDATE:** Esto modifica los documentos existentes en una colección.

        `db.collection.updateOne()`

        `db.collection.updateMany()`

        `db.collection.replaceOne()`

Así es como actualizaría un documento en la colección de los usuarios:

        ```
        db.users.updateOne(
        { firstname: “Marta” },
            {
               $set: { “rol”, “User”}
             }
        )
        ```


💡 ## Por qué es interesante para el proyecto

Todo el contenido relacionado se almacena en un solo documento, lo que facilita añadir nuevas funciones o almacenar contenido generado por el usuario, como comentarios, tareas y el seguimiento y estado de las mismas.

🧐 ## Curiosidades: BSON VS JSON

BSON puede almacenar varios tipos de datos adicionales que no están disponibles en JSON estándar. Algunos tipos adicionales que BSON puede acomodar son:
- **ObjectId:** Un identificador único y pequeño, rápido de generar y ordenado.
- **Date:** Para almacenar fechas y marcas de tiempo.
- **BinData:** Para almacenar información binaria o contenido de archivos.
- **Timestamp:** Consta de 64 bits para representar marcas de tiempo precisas.
- **Datos numéricos:** BSON permite almacenar enteros de 4 u 8 bytes y números reales de 8 bytes más eficientemente que JSON.

Además, BSON admite la representación de estructuras y tipos más complejos, lo que lo hace más versátil para el almacenamiento y transmisión en sistemas como MongoDB.

📚  ## Fuentes

- Ibm. (2023, 8 marzo). [¿Qué es MongoDB? | IBM. MongoDB](https://www.ibm.com/es-es/topics/mongodb)

- CodigoMentor. (2023, 12 abril). [Aprende MongoDB desde cero - NoSQL Base de Datos [Vídeo]](https://www.youtube.com/watch?v=uLzyi2D5iu0). YouTube.

- JSON vs. BSON: Format Differences, Uses, Advantages, & More. (2024, 27 agosto). [Couchbase](https://www.couchbase.com/es/resources/concepts/json-vs-bson/)

- [¿Qué tipos de datos podemos utilizar en MongoDB? - Aula301](https://aula301.com/tipos-datos-podemos-utilizar-mongodb/). (2017, 27 febrero). Aula301.


