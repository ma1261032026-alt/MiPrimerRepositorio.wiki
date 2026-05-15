Ejercicio 2: Terminal de Cobro Seguro

​Objetivo:
​Crear un sistema de facturación con precisión bancaria y manejo de errores mediante el uso de tipos de datos financieros.

​Lógica Técnica:
​Precisión Financiera: Se utiliza la clase Decimal para garantizar que los cálculos de moneda no tengan errores de redondeo binario (comunes en los float).

​Robustez (Try-Except): Se implementó un bloque de captura de errores para ValueError e InvalidOperation. Esto permite que el programa lance una advertencia sin cerrarse si el usuario ingresa letras o símbolos no numéricos.

​Valor Centinela: El flujo se controla con un bucle while True que solo se rompe (break) cuando se detecta el valor 0, permitiendo procesar múltiples productos en una sola sesión.
​
Código Implementado:
from decimal import Decimal, InvalidOperation

total = Decimal("0")

while True:
    entrada = input("Ingrese el precio del producto (o '0' para finalizar): ")
    
    try:
        monto = Decimal(entrada)
        
        if monto == 0:
            break
            
        total += monto
        
    except (ValueError, InvalidOperation):
        print("Advertencia: El valor ingresado no es un número válido. Intente de nuevo.")

print(f"El total es: ${total:.2f}")