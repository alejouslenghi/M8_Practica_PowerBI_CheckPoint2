# M8_Practica_PowerBI_CheckPoint2

🚀 Evolución del Proyecto: De ETL a Modelo de Datos Inteligente
En este segundo checkpoint, el objetivo principal fue transformar el flujo de datos limpio y estructurado del módulo anterior en un modelo analítico funcional, implementando un esquema en estrella, inteligencia temporal y métricas avanzadas en DAX.

📋 Pasos Realizados (Del Checkpoint 1 al Checkpoint 2)
1. Configuración del Esquema en Estrella y Relaciones
Se configuraron las relaciones del modelo bajo un diseño de Esquema en Estrella, conectando las tablas de dimensiones con la tabla de hechos (Fact_Ventas) mediante claves foráneas.

Se establecieron relaciones de Cardinalidad Uno a Varios (1:N) asegurando que el lado "1" pertenezca siempre a las tablas de dimensiones (Dim_Clientes, Dim_Productos, Dim_Categorias, Dim_Fechas).

Se configuró la Dirección del filtro cruzado en sentido único (desde las dimensiones hacia la tabla de hechos) para evitar ambigüedades y asegurar la integridad de los cálculos analíticos.

2. Creación e Integración de la Tabla Calendario (Dim_Fechas)
Se generó la tabla de fechas utilizando funciones DAX a partir del rango de transacciones de las ventas (MIN y MAX de la fecha de venta).

Se añadieron columnas calculadas clave para el análisis temporal: Año, Mes Número, Mes Nombre, Trimestre y Semana.

Se estableció formalmente la configuración de la tabla seleccionando "Marcar como tabla de fechas" sobre la columna Date, un paso fundamental para habilitar de forma nativa las funciones de inteligencia temporal en DAX.

3. Estructuración del Contenedor de Métricas (_Medidas)
Se creó una tabla calculada exclusiva y dedicada (_Medidas) para centralizar la gobernanza de todas las métricas de negocio, eliminando la Columna 1 por defecto para asignarle el ícono corporativo de calculadora.

4. Desarrollo de la Librería de KPIs (Medidas DAX)
Se implementaron cinco medidas core esenciales para el motor analítico:

Total Ventas: Agregación básica utilizando SUM sobre el total de transacciones.

Ventas Online: Segmentación condicional avanzada utilizando la función CALCULATE filtrando por el canal digital.

Ventas YTD: Acumulado del año a la fecha mediante funciones de inteligencia temporal (TOTALYTD).

Ventas LY: Cálculo comparativo del mismo período del año anterior utilizando SAMEPERIODLASTYEAR.

% Crecimiento Anual: Métrica optimizada utilizando variables (VAR) para almacenar los cálculos previos de ventas actuales y del año anterior, combinadas con la función DIVIDE para prevenir errores por divisiones entre cero, y formateada de manera nativa como porcentaje.

5. Validación Analítica del Modelo
Se construyó una página de reporte estructurada con una Matriz cruzando Mes Nombre en filas y Año en columnas, evaluando de forma cruzada el comportamiento de Total Ventas, Ventas YTD, Ventas LY y % Crecimiento Anual para garantizar coherencia en los acumulados y el manejo de celdas vacías (BLANK) en períodos sin historial.
