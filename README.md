# Proyecto 07: Sistema Multirubro de Checklist Normativo para Prevención de Riesgos

## Descripción del proyecto

Este proyecto desarrolla una base normativa estructurada para apoyar evaluaciones de cumplimiento en prevención de riesgos, seguridad, higiene y condiciones de trabajo.

El objetivo principal es transformar documentos normativos, listas de chequeo y tipificadores de infracciones en una base de datos utilizable para una futura aplicación de checklist digital.

La aplicación proyectada permitirá registrar empresas o faenas, aplicar evaluaciones por rubro o normativa, guardar respuestas, asociar documentos, consultar registros históricos y generar informes preventivos.

## Contexto

En prevención de riesgos, muchas exigencias legales son transversales a distintos rubros, como servicios higiénicos, comedores, vías de escape, extintores, reglamento interno, Comité Paritario, Departamento de Prevención, derecho a saber, elementos de protección personal y condiciones básicas de seguridad.

También existen exigencias específicas o condicionales que aplican solo cuando existe una actividad, exposición o proceso determinado, por ejemplo plaguicidas, maquinaria agrícola, cámaras de frío, ruido, sustancias peligrosas, transporte de trabajadores, subcontratación o faenas temporales.

Por esta razón, el proyecto se plantea como una solución multirubro, adaptable a comercio, agricultura, industria, construcción, servicios, oficinas, contratistas y otros sectores.

## Objetivo general

Construir una base normativa multirubro que permita estructurar checklists de cumplimiento en prevención de riesgos, incorporando criterios de aplicabilidad transversal, sectorial y condicional.

## Objetivos específicos

- Extraer información desde documentos normativos y listas de chequeo.
- Procesar y estructurar ítems de cumplimiento preventivo.
- Filtrar contenidos relacionados con prevención de riesgos, higiene, seguridad y gestión preventiva.
- Clasificar los ítems según rubro, normativa y tipo de aplicabilidad.
- Construir una base para futura aplicación de evaluación en terreno.
- Diseñar un modelo de datos para registrar empresas, faenas, evaluaciones, respuestas, documentos asociados y resultados.
- Proteger la información sensible mediante una versión pública demostrativa.

## Fuentes utilizadas

Las fuentes iniciales del proyecto incluyen:

- Lista de autoverificación de cumplimiento normativo para el sector comercio.
- Lista de autoverificación de cumplimiento normativo para el sector agrícola.
- Tipificador de hechos infraccionales y pauta para aplicar multas administrativas de la Dirección del Trabajo.

Estas fuentes se utilizan como base inicial para extraer, ordenar y clasificar requisitos normativos. El proyecto no queda limitado a esos sectores.

## Consideraciones de privacidad

Los archivos originales se mantienen en data/raw/ y no se publican en GitHub.

La versión pública del proyecto no debe incluir:

- RUT reales.
- Direcciones reales.
- Nombres de empresas reales.
- Datos personales de solicitantes o trabajadores.
- Evidencias fotográficas reales.
- Informes privados.
- Documentos internos de empresas.

El proyecto público utiliza bases procesadas, estructuras demostrativas y datos preparados para fines de portafolio.

## Estructura del proyecto

proyecto_07_checklist_normativo_prevencion_riesgos/

- app/
- data/raw/
- data/processed/
- docs/
- notebooks/
- outputs/graficos/
- outputs/reportes/
- README.md
- requirements.txt

## Metodología

El desarrollo se realizó en etapas:

1. Creación de estructura del proyecto.
2. Inventario de documentos fuente.
3. Extracción de texto desde archivos PDF y Word.
4. Identificación de contenido relacionado con prevención de riesgos.
5. Filtrado del tipificador de infracciones hacia registros preventivos.
6. Extracción de ítems de checklist desde listas de autoverificación.
7. Clasificación de requisitos por categoría preventiva.
8. Construcción de una base multirubro.
9. Clasificación de ítems como transversales, sectoriales o condicionales.
10. Creación de un índice de búsqueda para futura aplicación.
11. Diseño del modelo de datos para empresas, faenas, evaluaciones y respuestas.
12. Documentación técnica del proyecto.

## Resultados principales

Durante el procesamiento inicial se generaron los siguientes componentes:

- Base preventiva del tipificador de infracciones.
- Checklist agrícola preventivo depurado.
- Checklist comercio procesado.
- Checklist normativo multirubro.
- Clasificación por tipo de aplicabilidad.
- Catálogo de rubros.
- Catálogo de normativas.
- Modelo Excel para futura app.
- Diccionario de datos.
- Bitácora técnica del proyecto.
- Propuesta inicial de aplicación.

## Enfoque multirubro

Los ítems del checklist se clasifican en tres tipos:

### 1. Transversales

Aplican de forma general a distintos lugares de trabajo, por ejemplo servicios higiénicos, agua potable, comedores, vestidores, extintores, vías de escape, señalización, instalaciones eléctricas, reglamento interno, Comité Paritario, derecho a saber y elementos de protección personal.

### 2. Sectoriales

Aplican principalmente a actividades específicas, por ejemplo plaguicidas, maquinaria agrícola, packing, cámaras de frío, transporte agrícola y procesos con exposición a agentes específicos.

### 3. Condicionales

Aplican solo si existe una condición determinada, por ejemplo presencia de contratistas, mujeres embarazadas, trabajadores menores de edad, uso de maquinaria, exposición a ruido, sustancias peligrosas, campamentos, faenas temporales o comedores móviles.

## Modelo futuro de aplicación

La futura app deberá permitir:

- Registrar empresas.
- Registrar faenas.
- Registrar solicitantes.
- Seleccionar rubro.
- Seleccionar normativa o checklist.
- Aplicar evaluación.
- Marcar Cumple, No cumple o No aplica.
- Agregar observaciones.
- Asociar evidencias o documentos.
- Guardar resultados por empresa y evaluación.
- Consultar registros por empresa, faena o ID.
- Exportar resultados a Excel.
- Generar informes de cumplimiento.
- Analizar resultados históricos.

## Herramientas utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- pypdf
- python-docx
- openpyxl
- Git y GitHub

## Próximos pasos

- Revisar calidad de los ítems extraídos.
- Depurar duplicados.
- Mejorar clasificación de categorías preventivas.
- Fortalecer cruce entre checklist y tipificador de infracciones.
- Crear datos demostrativos de empresas y evaluaciones.
- Desarrollar una primera app en Streamlit.
- Incorporar exportación a Excel.
- Incorporar generación de informes.
- Preparar una versión demostrativa para LinkedIn.

## Conclusión

Este proyecto conecta experiencia en prevención de riesgos con herramientas de análisis de datos, procesamiento documental y desarrollo de aplicaciones.

La propuesta permite transformar documentos normativos dispersos en una base estructurada y consultable, con potencial para apoyar evaluaciones preventivas, control de cumplimiento, gestión documental y generación de informes por empresa, faena y normativa.