# Tabla Dinámica
# Realiza la agrupación y cuenta los casos por cada valor único en "tipo_gestion"
conteo_por_tipo_gestion <- table(tabla_filtrada$TIPO_GESTION)
# Muestra el resultado
print(conteo_por_tipo_gestion)
# Ordena los resultados por frecuencia descendente
conteo_ordenado <- sort(conteo_por_tipo_gestion, decreasing = TRUE)
# Muestra el resultado ordenado
print(conteo_ordenado)