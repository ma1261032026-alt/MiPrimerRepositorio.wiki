Ejercicio 5: Transformación de Privacidad

​Objetivo:
​Anonimizar nombres de usuario mediante la inversión del orden jerárquico (Apellido primero) y la aplicación de un formato de segmentación por puntos.

​Lógica Técnica:

​Manipulación de Listas y Slicing: Se utiliza el método .split() para convertir la cadena en una lista de palabras y luego se aplica el slicing negativo [::-1] para invertir el orden, asegurando que el apellido se procese antes que el nombre.

​Algoritmo de Formateo (Bucles Anidados): Se implementó un bucle for externo para recorrer las palabras y un bucle interno para iterar sobre cada carácter. Esto permite insertar un punto decimal tras cada letra para el proceso de anonimización.

​Refinamiento de Cadena: Se utiliza el método .strip(".") para eliminar puntos residuales al final de cada palabra y .join() para unir el resultado final con un separador visual (/), mejorando la legibilidad de la salida.

​Código Implementado:

Nombre_completo = input("Ingrese su nombre completo (Nombre y Apellido): ")

# Convertir a lista y usar slicing con paso negativo para invertir (Apellido primero)
palabras = Nombre_completo.split()
lista_invertida = palabras[::-1]

# Bucle anidado para formatear
resultado_final = []

for palabra in lista_invertida:
    letras_con_puntos = ""
    for letra in palabra:
        letras_con_puntos += letra + "."
    
    # Quitamos el último punto de la palabra para estética y agregamos a la lista
    resultado_final.append(letras_con_puntos.strip("."))

# Imprimir con separación clara entre apellido y nombre
print(" / ".join(resultado_final))