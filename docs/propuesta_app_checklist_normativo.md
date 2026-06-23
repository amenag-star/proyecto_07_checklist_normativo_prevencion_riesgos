
# Propuesta inicial de aplicación

## Nombre tentativo

App Checklist Normativo PRL

## Objetivo

Permitir la evaluación preventiva de empresas y faenas mediante checklists normativos multirubro, registrando resultados por empresa, faena, evaluación e ítem.

## Módulos propuestos

1. Registro de empresa
2. Registro de faena
3. Registro de solicitante
4. Selección de rubro
5. Selección de normativa o checklist
6. Aplicación de evaluación
7. Registro de observaciones
8. Asociación de evidencias o documentos
9. Generación de informe
10. Exportación a Excel
11. Consulta de historial por empresa, faena o ID de evaluación

## Búsquedas principales

- Buscar por empresa
- Buscar por RUT
- Buscar por ID de empresa
- Buscar por ID de evaluación
- Buscar por fecha
- Buscar por rubro
- Buscar por normativa
- Buscar por estado de cumplimiento

## Estructura de datos propuesta

El sistema debe guardar información en un archivo Excel o base SQLite.

Para una primera versión simple se propone Excel con hojas:

- empresas
- faenas
- evaluaciones
- respuestas_checklist
- documentos_asociados
- resumen_cumplimiento
- catalogo_rubros
- catalogo_normativas

## Privacidad

La versión pública del proyecto utilizará datos demostrativos. No se publicarán RUT, direcciones reales, nombres de empresas reales, documentos internos ni evidencias privadas.
