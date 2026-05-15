Ejercicio 2: Terminal de Cobro Seguro

Objetivo: Crear un sistema de facturación con precisión bancaria y manejo de errores.

​Lógica Técnica:

​Precisión Financiera: Se utilizó la clase Decimal para evitar errores de redondeo comunes en los float.

​Robustez: Implementación de try-except para capturar entradas no numéricas.

​Valor Centinela: Un bucle while que finaliza cuando se ingresa 0.

Código Implementado:
while True:
    try:
        precio = Decimal(input("Ingrese precio (0 para finalizar): "))
        if precio == 0: break
        total += precio
    except:
        print("Error: Ingrese un número válido.")