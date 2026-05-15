Ejercicio 1: Clasificación de Envíos

Objetivo: Automatizar la clasificación de paquetes mediante la extracción de categorías y la validación de rutas.

​Lógica Técnica:

​Validación de Seguridad: Control if not tracking para finalizar el programa si la entrada está vacía.

​Extracción Dinámica: Uso de split("-") para obtener la categoría y Slicing [5:-3] como método de respaldo.

​Operador Ternario: Determinación de ruta "Local" o "Internacional" usando .endswith("SV").
​
Código Implementado:
# Validación de seguridad
if not tracking:
    print("Error: La entrada está vacía. Finalizando programa.")
    exit()

# Extracción de la sección central (Categoría)
partes = tracking.split("-")
if len(partes) == 3:
    categoria = partes[1]
else:
    categoria = tracking[5:-3]

# Operador Ternario para determinar la ruta
resultado = "Ruta Local" if tracking.endswith("SV") else "Ruta Internacional"
print(f"Categoría: {categoria} | {resultado}")