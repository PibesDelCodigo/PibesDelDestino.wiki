
<img width="1805" height="1016" alt="TP_Final" src="https://github.com/user-attachments/assets/b0e63ce6-2e33-4253-857d-bee6ee5cd022" />


## **BC: Usuario**

**Usuario** (Aggregate Root)
Entidad principal del contexto de usuarios. Es la raíz de agregado porque agrupa las operaciones relacionadas a un usuario. Tiene métodos como modificarPerfil() y modificarPreferencias().

**UsuarioComún y Administrador** (Entity)
Tipos de Usuario, distinguen roles por patron de diseño.

**RepositorioUsuario** (Repository)
Encapsula el acceso a la persistencia de usuarios con operaciones CRUD sobre el agregado Usuario.

**FabricaUsuario** (Factory)
Centraliza la creación de instancias de Usuario.

**ListaSeguimiento** (Entity)
Representa la colección de destinos seguidos por un usuario. Pertenece al agregado Usuario (no tiene repo propio).

**LineaSeguimiento** (Value Object)
Elemento de la lista de seguimiento, identificado solo por el destino al que apunta. No tiene identidad propia por lo que es VO.

**Notificación** (Entity)
Registra mensajes enviados a un usuario. Se maneja dentro del agregado Usuario. 

**LineaNotificacion** (Value Object)
Contenido de una notificación. Como no tiene identidad propia es VO.

**Correo** (Value Object)
Dirección de correo del usuario. Se modela como VO porque depende del usuario.

**PreferenciaNotificación** (Value Object)
Configuración de cómo recibir notificaciones. VO porque se reemplaza completo si cambia

**Enumeraciones** (TipoEnvio, TipoFrecuencia)
Listas de opciones posibles para clase de notificacion.

**Monitor** (Service)
Servicio de aplicación orientado a métricas. No pertenece a ninguna entidad concreta, por eso es un servicio.

## **BC: Destino**

**Destino** (Aggregate Root)
Entidad principal del contexto de destinos. Raíz de agregado porque concentra calificaciones, comentarios, coordenadas.

**RepositorioDestino** (Repository)
Acceso a persistencia de destinos (buscar, agregar, actualizar).

**FabricaDestino** (Factory)
Crea instancias de destinos a partir de datos externos.

**GestionDestino** (Service)
Servicio de aplicación para búsquedas internas (por país o nombre). 

**GestionAPI** (Service)
Servicio que encapsula la consulta a la API externa. Lleva control de llamadas y obtiene información de destinos.

**Coordenadas** (Value Object)
VO que encapsula latitud/longitud. No tiene identidad propia, depende del destino, por lo que es VO.

**Calificación** (Value Object)
Contiene información de autor, valor, comentario. Consideramos que es publico. Se modela como VO debido a que se usa para almacenar atributos.


## **Relación entre clases y bounded contexts**

**BC Usuario**: gestiona usuarios, preferencias, seguimiento de destinos y notificaciones.

**BC Destino**: gestiona los destinos turísticos, su obtención desde API externa y sus calificaciones.

**Relación:**

Servicios del BC Destino (Gestión API, Gestión Destino) proveen datos al BC Usuario como mostrar destinos en lista de seguimiento.

* Usuario -> ListaSeguimiento -> Destino -> un usuario sigue destinos.

* Usuario -> Notificación -> recibe avisos según cambios en destinos, manejado por la capa de infraestructura.


