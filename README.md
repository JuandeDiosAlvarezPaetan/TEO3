# RSA y autenticación gráfica en Python

Ejercicio académico grupal que implementa RSA desde cero y lo combina con una autenticación por imágenes y PIN. Funciona en consola y no usa dependencias externas.

## Qué incluye

- Generación de claves RSA: primos aleatorios, máximo común divisor e inverso modular con el algoritmo extendido de Euclides.
- Cifrado y descifrado de texto, carácter por carácter.
- Autenticación con tres imágenes y tres PIN elegidos por el usuario.
- Una variante experimental llamada ERSA, que altera las claves con un valor aleatorio.

## Ejecutar

Requiere Python 3.

```bash
python Codigo.py
```

## Limitaciones

Es un ejercicio de aprendizaje y no debe usarse para proteger información real.

- Los primos son de 16 bits como máximo, un tamaño que se factoriza de inmediato.
- Cifra cada carácter por separado y sin relleno.
- La variante ERSA solo cifra. Al alterar las claves se pierde la relación matemática que permite descifrar.
