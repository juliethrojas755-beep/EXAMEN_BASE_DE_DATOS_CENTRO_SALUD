# MediSistema

Base de datos en MySQL para gestionar un centro de salud: médicos, empleados, pacientes, horarios, sustituciones y vacaciones.

## De qué trata

El centro de salud no tenía un sistema centralizado y era difícil saber quién estaba activo, quién de vacaciones, quién sustituyendo a quién y qué médico atiende a cada paciente. Esta base de datos lo soluciona con 6 tablas:

- **medico**: los médicos con su especialidad y su tipo (Titular, Interino o Sustituto). Cada médico tiene un empleado administrativo como supervisor.
- **empleado**: el personal no médico (ATS, Auxiliar de Enfermería, Celador y Administrativo).
- **paciente**: cada paciente tiene asignado un médico.
- **horario_consulta**: las franjas de consulta de cada médico (día de la semana, hora de inicio y fin).
- **sustitucion**: guarda quién sustituye a quién y entre qué fechas. Si la fecha de hoy cae dentro del período, la sustitución está activa.
- **vacacion**: las vacaciones de médicos y empleados, con su tipo (Planificada o Disfrutada) y sus fechas.

## Diagrama

```mermaid
erDiagram
    EMPLEADO ||--o{ MEDICO : supervisa
    MEDICO   ||--o{ PACIENTE : atiende
    MEDICO   ||--o{ HORARIO_CONSULTA : tiene
    MEDICO   ||--o{ SUSTITUCION : "sustituto / sustituido"
    MEDICO   ||--o{ VACACION : tiene
    EMPLEADO ||--o{ VACACION : tiene
```

En la carpeta `diagrama` está la imagen completa del modelo con todos los campos.

## Cómo ejecutarlo

1. Abrir MySQL Workbench.
2. Abrir y ejecutar `estructura.sql` (crea la base de datos y las tablas).
3. Abrir y ejecutar `datos.sql` (mete los datos de prueba).
4. Abrir `consultas.sql` y ejecutar cada consulta para ver los resultados.

Nota: las sustituciones "activas" de los datos de prueba van del 20/07/2026 al 14/08/2026. Si se prueba después de esas fechas, hay que cambiar la fecha_fin de las sustituciones 2 y 4 en `datos.sql` para que las consultas con `CURDATE()` devuelvan resultados.

## Funciones que se usan en las consultas

- `DATEDIFF(fin, inicio) + 1` → días entre dos fechas (el +1 es para contar los dos extremos).
- `TIMESTAMPDIFF(MINUTE, inicio, fin) / 60` → horas entre dos horas.
- `CURDATE()` → la fecha de hoy.

# Consultas

1. **Número de pacientes atendidos por cada médico**

Junto médicos con pacientes y cuento. Uso LEFT JOIN para que también salgan los médicos con 0 pacientes.

```sql
SELECT m.nombre, m.apellidos, COUNT(p.id_paciente) AS pacientes
FROM medico m
LEFT JOIN paciente p ON p.id_medico = m.id_medico
GROUP BY m.id_medico
ORDER BY pacientes DESC;
```

2. **Total de días de vacaciones planificadas y disfrutadas por cada empleado**

Sumo los días de cada período y agrupo por empleado y por tipo de vacación: cada empleado sale con una fila de planificadas y otra de disfrutadas.

```sql
SELECT e.nombre, e.apellidos, v.tipo,
       SUM(DATEDIFF(v.fecha_fin, v.fecha_inicio) + 1) AS dias
FROM empleado e
JOIN vacacion v ON v.id_empleado = e.id_empleado
GROUP BY e.id_empleado, v.tipo
ORDER BY e.id_empleado;
```

3. **Médicos con mayor cantidad de horas de consulta en la semana**

Sumo los minutos de todas las franjas de cada médico, los paso a horas y ordeno de mayor a menor.

```sql
SELECT m.nombre, m.apellidos,
       SUM(TIMESTAMPDIFF(MINUTE, h.hora_inicio, h.hora_fin)) / 60 AS horas_semana
FROM medico m
JOIN horario_consulta h ON h.id_medico = m.id_medico
GROUP BY m.id_medico
ORDER BY horas_semana DESC;
```

4. **Número de sustituciones realizadas por cada médico sustituto**

Me quedo solo con los médicos de tipo Sustituto y cuento cuántas veces aparecen como sustituto en la tabla de sustituciones.

```sql
SELECT m.nombre, m.apellidos, COUNT(s.id_sustitucion) AS sustituciones
FROM medico m
LEFT JOIN sustitucion s ON s.id_medico_sustituto = m.id_medico
WHERE m.tipo = 'Sustituto'
GROUP BY m.id_medico
ORDER BY sustituciones DESC;
```

5. **Número de médicos que están actualmente en sustitución**

Cuento los médicos que están siendo sustituidos hoy: la fecha de hoy tiene que estar entre el inicio y el fin de la sustitución.

```sql
SELECT COUNT(DISTINCT id_medico_sustituido) AS total
FROM sustitucion
WHERE CURDATE() BETWEEN fecha_inicio AND fecha_fin;
```

6. **Horas totales de consulta por médico por día de la semana**

Como la consulta 3 pero separando por día de la semana.

```sql
SELECT m.nombre, h.dia_semana,
       SUM(TIMESTAMPDIFF(MINUTE, h.hora_inicio, h.hora_fin)) / 60 AS horas
FROM medico m
JOIN horario_consulta h ON h.id_medico = m.id_medico
GROUP BY m.id_medico, h.dia_semana
ORDER BY m.id_medico, h.dia_semana;
```

7. **Médico con mayor cantidad de pacientes asignados**

Cuento pacientes por médico, ordeno de mayor a menor y con LIMIT 1 me quedo con el primero.

```sql
SELECT m.nombre, m.apellidos, COUNT(*) AS pacientes
FROM medico m
JOIN paciente p ON p.id_medico = m.id_medico
GROUP BY m.id_medico
ORDER BY pacientes DESC
LIMIT 1;
```

8. **Empleados con más de 10 días de vacaciones disfrutadas**

Sumo solo las vacaciones de tipo Disfrutada y con HAVING me quedo con los que pasan de 10 días.

```sql
SELECT e.nombre, e.apellidos,
       SUM(DATEDIFF(v.fecha_fin, v.fecha_inicio) + 1) AS dias
FROM empleado e
JOIN vacacion v ON v.id_empleado = e.id_empleado
WHERE v.tipo = 'Disfrutada'
GROUP BY e.id_empleado
HAVING dias > 10;
```

9. **Médicos que actualmente están realizando una sustitución**

Aquí saco los sustitutos que están trabajando hoy (la 5 contaba a los sustituidos, esta lista a los que sustituyen).

```sql
SELECT m.nombre, m.apellidos, s.fecha_inicio, s.fecha_fin
FROM medico m
JOIN sustitucion s ON s.id_medico_sustituto = m.id_medico
WHERE CURDATE() BETWEEN s.fecha_inicio AND s.fecha_fin;
```

10. **Promedio de horas de consulta por médico por día de la semana**

Divido las horas totales de la semana entre los días distintos que el médico pasa consulta.

```sql
SELECT m.nombre, m.apellidos,
       ROUND(SUM(TIMESTAMPDIFF(MINUTE, h.hora_inicio, h.hora_fin)) / 60
             / COUNT(DISTINCT h.dia_semana), 2) AS promedio_diario
FROM medico m
JOIN horario_consulta h ON h.id_medico = m.id_medico
GROUP BY m.id_medico;
```

11. **Empleados con mayor número de pacientes atendidos por los médicos bajo su supervisión**

Encadeno empleado → médicos que supervisa → pacientes de esos médicos, y cuento.

```sql
SELECT e.nombre, e.apellidos, COUNT(p.id_paciente) AS pacientes
FROM empleado e
JOIN medico m ON m.id_supervisor = e.id_empleado
LEFT JOIN paciente p ON p.id_medico = m.id_medico
GROUP BY e.id_empleado
ORDER BY pacientes DESC;
```

12. **Médicos con más de 5 pacientes y total de horas de consulta en la semana**

Cuento los pacientes por médico y las horas las saco con una subconsulta aparte, porque si junto pacientes y horarios en el mismo JOIN las filas se multiplican y la suma sale mal.

```sql
SELECT m.nombre, m.apellidos,
       COUNT(p.id_paciente) AS pacientes,
       (SELECT SUM(TIMESTAMPDIFF(MINUTE, hora_inicio, hora_fin)) / 60
        FROM horario_consulta h
        WHERE h.id_medico = m.id_medico) AS horas_semana
FROM medico m
JOIN paciente p ON p.id_medico = m.id_medico
GROUP BY m.id_medico
HAVING pacientes > 5;
```

13. **Total de días de vacaciones planificadas y disfrutadas por cada tipo de empleado**

Como la 2 pero agrupando por tipo de empleado en vez de por empleado.

```sql
SELECT e.tipo AS tipo_empleado, v.tipo AS tipo_vacacion,
       SUM(DATEDIFF(v.fecha_fin, v.fecha_inicio) + 1) AS dias
FROM empleado e
JOIN vacacion v ON v.id_empleado = e.id_empleado
GROUP BY e.tipo, v.tipo
ORDER BY e.tipo;
```

14. **Total de pacientes por cada tipo de médico**

Cuento pacientes agrupando por el tipo del médico (Titular, Interino, Sustituto).

```sql
SELECT m.tipo, COUNT(p.id_paciente) AS pacientes
FROM medico m
LEFT JOIN paciente p ON p.id_medico = m.id_medico
GROUP BY m.tipo;
```

15. **Total de horas de consulta por médico y día de la semana**

Suma de horas agrupando por médico y día.

```sql
SELECT m.nombre, h.dia_semana,
       SUM(TIMESTAMPDIFF(MINUTE, h.hora_inicio, h.hora_fin)) / 60 AS horas
FROM medico m
JOIN horario_consulta h ON h.id_medico = m.id_medico
GROUP BY m.id_medico, h.dia_semana;
```

```

## Archivos del repositorio

- `estructura.sql`: crea la base de datos y las tablas con sus claves.
- `datos.sql`: datos de prueba.
- `consultas.sql`: las 20 consultas listas para ejecutar.
- `diagrama/`: imagen del modelo.
