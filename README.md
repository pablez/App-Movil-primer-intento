# Guía de instalación y ejecución del proyecto

Este proyecto es una aplicación móvil desarrollada con Ionic, Angular y Capacitor.

## Requisitos previos

1. **Node.js** (versión recomendada: 18.x o superior)
2. **npm** (se instala junto con Node.js)
3. **Ionic CLI**
   ```bash
   npm install -g @ionic/cli
   ```
4. **Git**
5. **Android Studio** (para compilar y ejecutar en Android)

## Pasos para clonar y ejecutar el proyecto

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/pablez/App-Movil-primer-intento.git
   cd App-Movil-primer-intento/primer-intento
   ```

2. **Instalar dependencias**
   ```bash
   npm install
   ```

3. **Ejecutar la app en el navegador**
   ```bash
   ionic serve
   ```

4. **Compilar y ejecutar en Android**
   - Conecta tu dispositivo o usa un emulador.
   - Ejecuta:
     ```bash
     ionic build
     npx cap sync android
     npx cap open android
     ```
   - Desde Android Studio, ejecuta la app en tu dispositivo/emulador.

## Notas adicionales
- Si modificas el código, repite los pasos de build y sync para ver los cambios en Android.
- Consulta la documentación oficial de [Ionic](https://ionicframework.com/docs) y [Capacitor](https://capacitorjs.com/docs) para más detalles.

---

¡Listo! Ahora puedes comenzar a trabajar con el proyecto.
