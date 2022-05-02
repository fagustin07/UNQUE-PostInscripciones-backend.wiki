### Endpoints principales

- Registrar alumnos:

`http://dominio/api/alumnos/registrar`

- Crear materias:

`http://dominio/api/materia/crear`

- Crear comisiones:

`http://dominio/api/comision/crear`

- Cargar solicitudes de un alumno:

`http://dominio/api/alumnos/cargar-solicitudes/{legajo}`

- Cambiar estado de una solicitud

`http://dominio/api/alumnos/solicitudes/{id}/cambiar-estado`

- Oferta academica para un cuatrimestre dado

`http://dominio/api/cuatrimestre/oferta`

- Obtener las comisiones de una materia dada

`http://dominio/api/comision/materia/{codigoMateria}`
 
_Nota: todos los endpoints estan bien documentados con swagger, por lo que esta pagina es solo para dar un pantallazo de lo mas importante a tener en cuenta._

### Flujo propuesto

- Registrar uno o varios alumnos.
- Crear materias.
- Crear comisiones para esa materia.
- Crear solicitudes con un alumno, utilizando los IDs de las comisiones que queremos solicitar.
- Aprobar o rechazar solicitudes utilizando endpoints correspondientes.
- (Opcional) Revisar formulario del alumno para comprobar el cambio de estado de las solicitudes.