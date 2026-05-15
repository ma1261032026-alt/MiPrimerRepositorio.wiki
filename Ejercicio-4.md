Ejercicio 4: Auditoría de Registros
​
Objetivo:
​Auditar una secuencia de 50 registros controlando el flujo mediante protocolos de filtrado y una parada de emergencia por seguridad.

​Lógica Técnica:

​Manejo de Iteraciones: Se utiliza la función range(1, 51) dentro de un bucle for para generar y recorrer de forma exacta la secuencia del 1 al 50.

​Filtro de Omisión (continue): Se emplea el operador módulo (% 3 == 0) para identificar de forma matemática los registros que son múltiplos de 3 (simulando datos corruptos). Al cumplirse, la instrucción continue salta el resto del bloque y pasa directo a la siguiente iteración sin procesar el registro actual.

​Protocolo de Parada (break): Se incluye una condición crítica que evalúa si el identificador es igual a 42. Al detectarse, la instrucción break rompe el ciclo de forma inmediata y definitiva, deteniendo toda la auditoría por una simulación de brecha de seguridad.

​Código Implementado:

# Auditoría de 50 registros (1 a 50)
for id_registro in range(1, 51):
    # Filtro de Omisión: Múltiplos de 3 (corruptos)
    if id_registro % 3 == 0:
        continue
    
    # Protocolo de Parada: Brecha de seguridad en 42
    if id_registro == 42:
        print("!!! Brecha de seguridad detectada en ID 42. Deteniendo proceso.")
        break
    
    print(f"Procesando registro ID: {id_registro}")