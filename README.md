[README_GitHub_Problema5.md](https://github.com/user-attachments/files/35687120/README_GitHub_Problema5.md)
# Problema 5 – Cálculo de horas semanales de trabajadores

Proyecto académico de Fundamentos de Programación (UNAD), Fase 5 – Evaluación Final POA.

## Descripción
El programa recibe una matriz con cuatro recursos y sus horas trabajadas de lunes a viernes. Calcula el total semanal y clasifica cada jornada como `Sobretiempo` cuando supera 40 horas o `Horario estándar` cuando es igual o inferior a 40 horas.

## Estructuras utilizadas
- Matriz (lista de listas) para almacenar los registros.
- Función `calcular_jornada()` para sumar y clasificar las horas.
- Ciclo `for` para recorrer los recursos.
- Condicional `if/else` para aplicar la regla de 40 horas.

## Ejecución
Requiere Python 3.

```bash
python Problema5_Horas_Semanales.py
```

## Datos de prueba
El programa contiene cuatro filas de ejemplo. Los datos son ilustrativos y se utilizan para verificar el funcionamiento del algoritmo.

## Resultado esperado
- Carlos: 40 horas – Horario estándar.
- Laura: 44 horas – Sobretiempo.
- Andres: 38 horas – Horario estándar.
- Diana: 44 horas – Sobretiempo.
