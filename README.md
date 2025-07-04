# Text Encryptor

**Text Encryptor** es una aplicación web desarrollada como parte del Challenge de Alura Latam. Permite encriptar y desencriptar mensajes de texto usando un sistema sencillo de sustitución de vocales, pensado para practicar lógica de programación y manipulación del DOM en JavaScript.

## Características

- **Encriptado de texto:** Convierte las vocales de un texto en combinaciones de letras específicas.
    - Reglas de encriptado:
        - `e` → `enter`
        - `i` → `imes`
        - `a` → `ai`
        - `o` → `ober`
        - `u` → `ufat`
- **Desencriptado:** Revierte el texto encriptado a su forma original siguiendo las reglas anteriores.
- **Interfaz amigable:** 
    - Área de texto para ingresar el mensaje a encriptar o desencriptar.
    - Botones para encriptar, desencriptar y copiar el resultado.
    - Mensajes de ayuda y validación (solo permite letras minúsculas y sin acentos).
    - Estética cuidada y diseño responsivo (adaptable a dispositivos móviles).
    - Iconos y animaciones SVG.
- **Funcionalidad de copiar:** Permite copiar el texto procesado con un solo clic.
- **Validaciones de entrada:** Solo acepta letras minúsculas y espacios.

## ¿Cómo funciona?

1. **Ingresa el texto:** Escribe el mensaje que deseas encriptar o desencriptar en la caja principal.
2. **Selecciona la acción:** Haz clic en “Encriptar” para transformar el texto, o en “Desencriptar” para revertirlo.
3. **Copia el resultado:** Usa el botón “Copiar” para guardar el texto procesado en el portapapeles.

## Estructura del proyecto

- `index.html` — Página principal y estructura de la aplicación.
- `src/script.js` — Lógica de encriptado, desencriptado y manejo de la interfaz.
- `src/style.css` — Estilos para la aplicación y diseño responsivo.
- `/icon` — Iconos SVG utilizados en la interfaz.

## Requisitos

No requiere instalación de dependencias externas. Simplemente abre `index.html` en tu navegador.

## Demo

Puedes acceder a una demo abriendo el archivo `index.html` en tu navegador favorito.

---

Desarrollado por **Ymid Ortega** para el Challenge de Alura Latam.
