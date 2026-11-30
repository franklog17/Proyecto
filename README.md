# TC 1028 Proyecto Gestor de Finanzas

Este proyecto es una aplicación interactiva desarrollada para la materia TC 1028. El programa está diseñado de forma modular, siguiendo las directrices del estándar PEP 8 (nombres en `snake_case`, constantes en mayúsculas, sangría de 4 espacios, líneas cortas y separación de funciones) y aplicando las buenas prácticas vistas en clase, separando el código en funciones independientes con paso de parámetros y retornos (`return`) para reutilizarlas en cada parte del menú.

# Gestor de Finanzas Personales

## Contexto

El control de las finanzas personales es crucial para el bienestar financiero individual. Muchas personas tienen dificultades para llevar un registro constante de sus ingresos y gastos diarios, lo que dificulta conocer su saldo disponible en tiempo real o detectar patrones de consumo excesivo.

Este programa ofrece una herramienta ligera y funcional en terminal con Python 3 que actúa como una libreta interactiva de ingresos y egresos. Permite trabajar con múltiples usuarios, registrando los perfiles en `usuarios.txt` y guardando los movimientos de cada persona en su propio archivo `transacciones_<usuario>.txt` para conservar el historial entre sesiones. A través de su menú interactivo puedes registrar ingresos y gastos validando que los montos sean mayores a cero, consultar el balance neto, revisar historiales y estadísticas (total, promedio, mayor y menor), buscar movimientos por palabra clave y realizar cálculos rápidos en una calculadora auxiliar sin alterar tus registros.

## Instrucciones

Descargar el archivo y correr en terminal con:

python Proyecto.py

o abrir en Thonny o Visual Studio Code y dar botón de play.

Seguir las opciones y preguntas que aparecen en pantalla (puedes escribir cancelar o c para regresar al menú). El programa ya incluye las instrucciones en consola y no usa bibliotecas externas o no estándar.

gracias por visitar
