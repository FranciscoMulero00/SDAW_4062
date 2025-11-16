# 🚀 Proyecto SDAW_XXXX  
Aplicación web básica desarrollada en Node.js y Express, diseñada como parte de una práctica para aprender control de versiones con Git y GitHub, así como el flujo completo de trabajo en un entorno de desarrollo real.

---

## 📌 1. Descripción del proyecto
Este proyecto consiste en una pequeña aplicación web que muestra un mensaje personalizado al usuario al pulsar un botón.  
Incluye un servidor local creado con Node.js y Express, y está estructurado siguiendo buenas prácticas de desarrollo y control de versiones.

El objetivo principal es adquirir experiencia en:

- Uso de Git y GitHub.
- Creación y gestión de ramas.
- Realización de *pull requests*.
- Documentar adecuadamente un proyecto.
- Desplegar una aplicación web sencilla con Node.js.

---

## 📁 2. Estructura del proyecto

SDAW_XXXX/
├── index.html # Página principal con botón interactivo
├── script.js # Lógica del botón en JavaScript
├── server.js # Servidor local con Express
├── package.json # Dependencias y scripts de Node.js
├── .gitignore # Exclusión de archivos temporales
└── README.md # Documentación del proyecto

yaml
Copiar código

---

## 💻 3. Requisitos previos

Antes de ejecutar el proyecto, asegúrate de tener instalado:

- **Node.js** (v14+ recomendado)
- **Git**
- **Visual Studio Code** (opcional pero recomendado)

---

## ▶️ 4. Cómo ejecutar el servidor en local

Sigue estos pasos en la terminal dentro de la carpeta del proyecto:

### 1️⃣ Instalar dependencias
```bash
npm install
## 2️⃣ Ejecutar el servidor local
bash
Copiar código
npm start
3️⃣ Acceder desde el navegador
Abre la siguiente URL:

http://localhost:3000

🧩 5. Archivos principales
✔ index.html
Incluye un botón que muestra el mensaje:

Hola [nombre del estudiante]
(personaliza tu nombre en script.js)

✔ script.js
Maneja el evento del botón para mostrar el saludo.

✔ server.js
Servidor básico con Express que sirve los archivos estáticos del proyecto.

🛠️ 6. Comandos Git utilizados
Durante el desarrollo de esta práctica se emplearon los siguientes comandos:

git init — Inicializa un repositorio local.

git add . — Añade los archivos al área de staging.

git commit -m "mensaje" — Crea un commit con los cambios registrados.

git status — Muestra el estado del repositorio.

git log — Muestra el historial de commits.

git branch — Lista o crea ramas nuevas.

git checkout rama — Cambia entre ramas.

git merge rama — Fusiona una rama con la actual.

git push origin rama — Envía los cambios al repositorio remoto.

git pull — Actualiza el repositorio local desde GitHub.

git revert — Revierte un commit manteniendo el historial.

git restore archivo — Restaura cambios en un archivo.

🌿 7. Trabajo con ramas (branching)
Se crearon dos ramas adicionales para la práctica:

🔹 rama1_nombreApellido
Incluye descripciones detalladas de los comandos Git.

🔹 rama2_nombreApellido
Incluye el resultado del comando:

git log --oneline
Ambas ramas fueron subidas a GitHub y fusionadas mediante pull requests, manteniendo toda la información de cada rama.

🔀 8. Integración mediante Pull Requests
En GitHub se realizaron los siguientes pasos:

Subida de cada rama al repositorio remoto.

Creación de un pull request por cada rama hacia main.

Revisión de cambios y resolución de conflictos si aparecieron.

Aprobación y fusión manteniendo la integridad del historial.

🔎 9. Comprobación final
Después de realizar los pull requests, se verificó que:

El repositorio remoto contiene todas las ramas y merges.

El historial de commits refleja cada paso del desarrollo.

La rama main local está sincronizada mediante:

git pull origin main
📝 10. Conclusiones personales
Esta práctica me permitió comprender de manera clara y aplicada el funcionamiento completo de Git y GitHub.
Aprendí a:

Crear y gestionar repositorios locales y remotos.

Trabajar con ramas de manera organizada.

Utilizar pull requests como método de integración.

Resolver conflictos y mantener un historial de cambios limpio.

Documentar correctamente un proyecto real.

El uso de Node.js y Express también reforzó mis conocimientos en servidores básicos y arquitectura de proyectos web.