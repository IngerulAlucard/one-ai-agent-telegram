# Query SQL - Base de datos de empleados

Este archivo contiene el script SQL utilizado para crear una tabla de empleados y cargar datos de ejemplo dentro de la base de datos del proyecto.

La tabla se usó como parte del flujo del agente de IA para permitir consultas con datos estructurados y personalizar respuestas con información real del usuario.

## Objetivo

Crear una tabla llamada `empleados` con información básica de trabajadores, incluyendo datos como nombre, correo, departamento, puesto, fecha de ingreso, vacaciones disponibles, banco de horas y modalidad de trabajo.

Esta información puede ser consultada por el agente de IA para responder preguntas relacionadas con empleados, disponibilidad, modalidad laboral o datos internos de la empresa de ejemplo.

## Tabla creada

## Uso dentro del proyecto

Este script forma parte del ejercicio de integración entre el agente de IA y una base de datos.

La información cargada permite que el agente consulte datos estructurados y genere respuestas más personalizadas, por ejemplo:

- Consultar el saldo de vacaciones de un empleado.
- Revisar el banco de horas.
- Identificar la modalidad de trabajo.
- Buscar empleados por departamento.
- Consultar información mediante parámetros generados dinámicamente por IA.

## Relación con el agente de IA

Dentro del flujo del agente, esta base de datos puede utilizarse como herramienta para responder preguntas específicas del usuario.

Ejemplo de preguntas que el agente podría responder:

- ¿Cuántos días de vacaciones tiene Juan Silva?
- ¿Qué empleados trabajan de forma remota?
- ¿Cuál es el banco de horas de María Gonzalez?
- ¿En qué departamento trabaja Eric Monné?
- ¿Qué empleados pertenecen al área de Ingeniería?

## Nota de compatibilidad

Este script está escrito con sintaxis similar a MySQL.

Si se utiliza en Supabase, que trabaja con PostgreSQL, puede ser necesario adaptar algunas partes del script antes de ejecutarlo, especialmente la definición del campo `id`, ya que `AUTO_INCREMENT` no es propio de PostgreSQL.

El SQL se conserva en este archivo tal como fue trabajado durante la práctica.

```sql
empleados
CREATE TABLE empleados (  
    id INT AUTO_INCREMENT PRIMARY KEY,  
    nombre VARCHAR(100) NOT NULL,  
    email VARCHAR(150) NOT NULL UNIQUE,  
    departamento VARCHAR(100) NOT NULL,  
    puesto VARCHAR(100) NOT NULL,  
    fecha_ingreso DATE NOT NULL,  
    saldo_vacaciones INT NOT NULL DEFAULT 0,  
    banco_horas DECIMAL(5,1) NOT NULL DEFAULT 0,  
    modalidad VARCHAR(20) NOT NULL DEFAULT 'hibrido'  
);

INSERT INTO empleados (nombre, email, departamento, puesto, fecha_ingreso, saldo_vacaciones, banco_horas, modalidad) VALUES  
('Juan Silva', 'juan.silva@empresa.com', 'Ingeniería', 'Ingeniero de Software', '2022-03-10', 20, 0.0, 'hibrido'),  
('María Gonzalez', 'maria.gonzalez@empresa.com', 'Recursos Humanos', 'Analista de RR. HH.', '2021-05-15', 5, 12.5, 'hibrido'),  
('Carlos Olivera', 'carlos.olivera@empresa.com', 'Finanzas', 'Analista Financiero', '2023-01-20', 0, 0.0, 'presencial'),  
('Ana Lima', 'ana.lima@empresa.com', 'Marketing', 'Especialista en Marketing', '2020-11-05', 15, -4.0, 'remoto'),  
('Pedro Santos', 'pedro.santos@empresa.com', 'Ventas', 'Ejecutivo de Ventas', '2022-08-01', 10, 8.0, 'hibrido'),  
('Fernanda Costa', 'fernanda.costa@empresa.com', 'Operaciones', 'Gerente de Operaciones', '2019-02-12', 30, 0.0, 'presencial'),  
('Rafael Mendez', 'rafael.mendez@empresa.com', 'TI', 'Analista de Soporte', '2023-06-10', 0, 15.5, 'hibrido'),  
('Juliana García', 'juliana.garcía@empresa.com', 'Ingeniería', 'Desarrolladora Front-end', '2021-09-25', 12, 0.0, 'remoto'),  
('Bruno Alvarez', 'bruno.alvarez@empresa.com', 'Diseño', 'Diseñador UX/UI', '2022-04-18', 8, 3.5, 'hibrido'),  
('Camila Herrera', 'camila.herrera@empresa.com', 'Atención al Cliente', 'Analista de Atención al Cliente', '2024-01-05', 0, 0.0, 'hibrido'),  
('Eric Monné', 'eric.monne@chocolatech.com', 'Producto', 'Instructor de Cursos', '2024-01-15', 25, 8.0, 'hibrido');

```
