# 📊 Análisis y segmentación de clientes de ConnectaTel

## Descripción del proyecto

Este proyecto analiza el comportamiento de los clientes de ConnectaTel durante 2024, utilizando información demográfica, planes contratados y registros de llamadas y mensajes.

El propósito es identificar problemas de calidad en los datos, conocer los patrones de consumo y clasificar a los clientes según su edad y nivel de uso para generar recomendaciones comerciales.

## Objetivos

- Evaluar la calidad de los datos.
- Corregir valores inválidos, valores sentinel y fechas fuera de rango.
- Analizar el comportamiento de llamadas y mensajes.
- Crear un perfil consolidado por usuario.
- Detectar valores atípicos.
- Segmentar a los clientes por edad y nivel de uso.
- Proponer recomendaciones para mejorar la oferta de planes.

## Datasets utilizados

El análisis utiliza tres datasets:

- `users`: información demográfica y contractual de los clientes.
- `usage`: registros de llamadas y mensajes realizados durante 2024.
- `plans`: características de los planes Básico y Premium.

Las tablas se relacionan mediante la columna `user_id`.

## Herramientas utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

## Etapas del análisis

### 1. Exploración inicial

- Revisión del número de filas y columnas.
- Identificación de tipos de datos.
- Análisis de variables numéricas y categóricas.
- Revisión de valores únicos.

### 2. Limpieza de datos

- Conversión de columnas de fecha.
- Corrección del valor sentinel `-999` en `age`.
- Reemplazo del valor `"?"` en `city`.
- Identificación y corrección de fechas posteriores a 2024.
- Análisis de valores ausentes.
- Conservación de ausencias estructurales en `duration` y `length`, ya que dependen del tipo de evento.

### 3. Creación del perfil de usuario

Los registros de uso se agruparon por `user_id` para calcular:

- Cantidad de mensajes.
- Cantidad de llamadas.
- Total de minutos de llamada.

Posteriormente, esta información se combinó con el dataset de usuarios para crear `user_profile`.

### 4. Análisis exploratorio

Se analizaron las distribuciones de:

- Edad.
- Cantidad de mensajes.
- Cantidad de llamadas.
- Total de minutos de llamada.
- Tipo de plan.

También se utilizaron histogramas y boxplots para identificar la forma de las distribuciones y posibles valores atípicos.

### 5. Tratamiento de outliers

Se detectaron valores atípicos superiores en las variables de uso.

Los valores máximos observados fueron:

- 17 mensajes.
- 15 llamadas.
- 155.69 minutos de llamada.

Estos registros se conservaron porque representan niveles de consumo posibles y pueden corresponder a clientes legítimamente más activos.

### 6. Segmentación de clientes

#### Segmentación por edad

- `Joven`: menos de 30 años.
- `Adulto`: de 30 a 59 años.
- `Adulto Mayor`: 60 años o más.

#### Segmentación por uso

- `Bajo uso`: menos de 5 llamadas y menos de 5 mensajes.
- `Uso medio`: menos de 10 llamadas y menos de 10 mensajes.
- `Alto uso`: resto de los casos.

## Resultados principales

- La mayor parte de los clientes pertenece al segmento de edad `Adulto`.
- El segmento de `Uso medio` concentra a la mayoría de los usuarios.
- Los clientes de `Alto uso` representan un grupo pequeño, pero potencialmente valioso.
- Los valores atípicos encontrados son viables y aportan información sobre los clientes con mayor actividad.
- La base de clientes está concentrada principalmente en personas de 30 años o más.

## Recomendaciones

- Diseñar un plan intermedio para el numeroso segmento de uso medio.
- Ofrecer planes premium o beneficios adicionales a los clientes de alto uso.
- Crear opciones básicas de menor costo para clientes de bajo uso.
- Analizar conjuntamente edad, plan, nivel de uso y cancelación.
- Diseñar campañas personalizadas para cada segmento.
- Dar seguimiento a los usuarios con consumo elevado para fomentar su fidelización.

## Cómo ejecutar el notebook

1. Descarga o clona este repositorio:

   ```bash
  S7 Version-Estudiante-Project-ConnectaTel.ipynb
