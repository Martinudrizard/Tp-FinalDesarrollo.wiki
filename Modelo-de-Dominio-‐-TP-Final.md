
<img width="3294" height="784" alt="Diagrama TPFINAL (1)" src="https://github.com/user-attachments/assets/a0143648-3555-45b7-aa0a-8cc49c3d45a8" />




---
Explicacion breve de cada clase y estereotipo DDD:
**# Core Domain**
* destino (aggregate root): representa un destino turistico, es el centro de la informacion y se encarga de coordinar el acceso a sus objetos de valor y entidades que estan relacionadas
* Usuario (aggregate root): representa al usuario del sistema, con los atributos como nombre, correo y preferencias. Es raiz de agregado ya que gestiona la cosnsitencia de las entidades asociadas como comentarios o notificaciones.
* Comentario (entity): depende de la identidad del usuario o destino. Tiene un id unico.
* Metrica (entity): registra la informacion cuatitativa como tipo, valor y fecha. Tiene un id propio ya que se encarga de rastrear individualmente en el tiempo.
* Notificacion (Entity): Alerta enviada al usuario. Tiene un id y atributos de estado como leida

**# Value Object**
* Coordenadas: se define por latitud y longitud. Solo importa el valor de sus atributos
* Preferecia: representa configuraciones del usuario

**# Domain Service*
DestinoService: tiene logica de negocio relacionada con busqueda/actualizacion de destinos y consulta a APIs externas
Notificiacion

Service: se encarga del envio y procesamiento de notificaciones
BusquedaService: tiene la logica de registrar y generar resultados de busqueda

**# Repositories**
DestinoRepository, UsuarioRepository, ComentarioRepository, MetricaRepository, NotificacionRepository: Manejan recuperación de entidades y agregados, siguiendo el patrón de repositorio de DDD

 **# External Service**
TicketMasterServie: obtiene eventos desde un sistema ajeno
GeoDbService: proporciona la informacion de las ciudades

Justificaciones
Aggregate roots: necesitan que sus entidades sean consistentes, como por ejemplo un destino no puede tener coordenadas invalidas
Entities: se distinguen por su identidad unica, incluso si otros atributos se repiten
Value objects: no tiene identidad propia, solo se identifican con sus propios valores
Domain services: se usan cuando la logica de negocio no va en una entidad o value object
Repositories: aislan la infraestructura de persistencia, manteniendo el dominio limpio

Relacion entre clases y bounded context
*Bounded context: Core Domain
   incluye destino, usuario, comentario, metrica, notificacion, coordenadas y preferencia
   Aca se encuentra la logica y la integridad

*Bounded context: Domain Services
   Servicios que operan sobre el dominio sin ser parte de las entidades
   Ejemplo: DestinoService interactua tanto con destino como con fuentes externas

*Bounded Context: Repositories
   Se encargan exclusivamente de la persistencia y recuperacion de objetos del dominio

*Bounded Context: External Service
   Interfaces con servicios externos, mantienen separado al dominio de dependencias de terceros


