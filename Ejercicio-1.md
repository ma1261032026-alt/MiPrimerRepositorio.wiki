Ejercicio 1: Clasificación de Envíos
​Objetivo: Automatizar la clasificación de paquetes según su origen y categoría mediante manipulación de cadenas.

​Lógica Técnica:
​
Lógica de Slicing: Se utilizó split("-") para aislar la categoría central, ignorando códigos de país y año.

​Optimización: Uso de un operador ternario para decidir la ruta (Local vs. Internacional) en una sola línea.

​Código Implementado:

# Fragmento principal del Ejercicio 1
categoria = codigo_envio.split("-")[1]
ruta = "Local" if codigo_envio.startswith("SV") else "Internacional"

print(f"Categoría: {categoria} | Ruta: {ruta}")
