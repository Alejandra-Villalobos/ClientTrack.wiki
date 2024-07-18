## Introducción

Este manual técnico proporciona una guía sobre la estructura y configuración de una aplicación desarrollada en React. La aplicación utiliza diversas librerías para mejorar la funcionalidad y la interfaz de usuario.

## Requisitos

Antes de empezar, asegúrate de tener instalados los siguientes componentes:

- [Node.js 14+](https://nodejs.org/)
- [npm 6+](https://www.npmjs.com/)

## Instalación

Sigue los pasos a continuación para clonar y ejecutar el proyecto localmente.

1. **Clonar el repositorio**

   ```bash
   git clone https://github.com/Alejandra-Villalobos/ClientTrack.git
   cd ClientTrack

2. **Instalación de dependencias**

    Instala las librerías del proyecto con el siguiente comando

        npm install

2. **Ejecutar el proyecto**

    Inicia el servidor con el siguiente comando

        npm start

    La aplicación estará disponible en localhost:3000

## Credenciales
Para poder acceder a la API de Google Maps crea un archivo <b>.env</b> en la raíz del repositorio y agrega una variable con el nombre <b>REACT_APP_GOOGLE_MAPS_API_KEY</b> para almacenar tu API key de Google

Utiliza las siguientes credenciales para poder acceder al sistema

    Usuario: prueba
    Contraseña: 12345

## Librerías Utilizadas

    @react-google-maps/api: Librería para la configuración de mapas de calor.
    @vis.gl/react-google-maps: Librería para la configuración de mapas de ubicaciones.
    antd: Componentes de diseño.
    react-icons: Conjunto de iconos.
    react-router-dom: Gestión del enrutamiento de páginas.
    react-toastify: Librería para mostrar notificaciones.
    tailwindcss: Framework de utilidades CSS para estilos rápidos y personalizados.

## Estructura del Proyecto
Carpeta src

    assets: Contiene archivos estáticos como imágenes, íconos, etc.
    components: Incluye los componentes reutilizables de la aplicación.
    mock: Almacena datos de prueba para clientes y un usuario para login.
    pages: Contiene las diferentes páginas de la aplicación.
    App.js: Gestiona el enrutamiento de las páginas.
    index.js: Punto de entrada principal de la aplicación.
    index.css: Contiene directivas de Tailwind, importación de fuentes y reglas CSS para algunos componentes.

Carpeta Raíz

    tailwind.config.js: Configuración de TailwindCSS y algunas extensiones de estilos.