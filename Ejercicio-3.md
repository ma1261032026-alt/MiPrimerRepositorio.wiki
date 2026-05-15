Ejercicio 3: Sensor Industrial

​Objetivo: Procesar lecturas de temperatura y disparar alertas de seguridad automáticas.
​
Lógica Técnica:

Estructura de Control: Uso de match-case (Python 3.10+) para detectar puntos críticos (0°C y 100°C).

​Clasificación Dinámica: Operador ternario para definir estados "Estable" o "Crítico" en el caso por defecto.

Código Implementado:
for t in lecturas:
    match t:
        case 0:
            print(f"{t}°C - Alerta: Punto de Congelación")
        case 100:
            print(f"{t}°C - Alerta: Punto de Ebullición")
        case _:
            # Operador Ternario interno para el rango 10-30
            estado = "Estado: Estable" if 10 <= t <= 30 else "Estado: Crítico"
            print(f"{t}°C - {estado}")