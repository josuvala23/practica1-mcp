# Grafo de conocimiento (MCP memory)

Fuente: `datos/calificaciones.csv`. Promedio final = media de los 3 parciales.
Criterio de aprobación: promedio >= 6.0.

## Entidades (9)

| Nombre | Tipo | Observaciones |
|--------|------|---------------|
| Ana Torres | alumno | Matricula: A001; Promedio final: 9.00; Aprueba |
| Bruno Salas | alumno | Matricula: A002; Promedio final: 6.17; Aprueba |
| Carla Mendez | alumno | Matricula: A003; Promedio final: 9.50; Aprueba |
| Diego Ruiz | alumno | Matricula: A004; Promedio final: 5.50; No aprueba |
| Elena Castro | alumno | Matricula: A005; Promedio final: 8.17; Aprueba |
| Fabian Ortiz | alumno | Matricula: A006; Promedio final: 6.83; Aprueba |
| Gabriela Luna | alumno | Matricula: A007; Promedio final: 9.50; Aprueba |
| Hector Vega | alumno | Matricula: A008; Promedio final: 5.33; No aprueba |
| Grupo ISC | grupo | Grupo de Ingenieria en Sistemas Computacionales; 8 alumnos |

## Relaciones (8)

| Desde | Relación | Hacia |
|-------|----------|-------|
| Ana Torres | pertenece_a | Grupo ISC |
| Bruno Salas | pertenece_a | Grupo ISC |
| Carla Mendez | pertenece_a | Grupo ISC |
| Diego Ruiz | pertenece_a | Grupo ISC |
| Elena Castro | pertenece_a | Grupo ISC |
| Fabian Ortiz | pertenece_a | Grupo ISC |
| Gabriela Luna | pertenece_a | Grupo ISC |
| Hector Vega | pertenece_a | Grupo ISC |

## Resultado de la búsqueda `search_nodes("No aprueba")`

2 nodos encontrados:

- **Diego Ruiz** (A004): promedio 5.50
- **Hector Vega** (A008): promedio 5.33

Los dos se relacionan con **Grupo ISC** mediante `pertenece_a`.
