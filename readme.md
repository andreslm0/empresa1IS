# Ingeniería de Software

## Proyecto: Landing Page

## Equipo de Trabajo:
* **Mexicano Zuñiga Alex Ivan** – Product Owner
* **Arredondo Delgado Janet** – Scrum Master

#### Developers
* **Barrera Dueñas Topilzin Natanael**
* **Deciderio Cervantes Josue Misael**
* **Lemus Díaz Andrés**
* **Muñiz Martinez Jesus Oswaldo**

---

## Descripción del Proyecto
Este proyecto consiste en el desarrollo de una **Single Page Application (SPA)** para una empresa de servicios digitales. El objetivo es presentar de manera clara, profesional y confiable quién es el equipo, qué servicios ofrece y sus capacidades técnicas para captar clientes potenciales.

**Características Principales:**
* **Diseño Responsive:** Adaptable a dispositivos móviles y de escritorio.
* **Arquitectura SPA:** Todo el contenido se presenta en una sola página con secciones diferenciadas.
* **Secciones Incluidas:** Identidad corporativa, descripción de la empresa, servicios, equipo de trabajo con fotos/roles, fortalezas individuales y contacto.

---

## Instrucciones
Para trabajar con este repositorio y visualizar el producto, siga estos pasos basados en los comandos básicos de Git[cite: 252]:

1.  **Clonar el repositorio:** `git clone https://github.com/usuario/mi-proyecto.git`
2.  **Sincronizar cambios:** Antes de editar, asegúrese de tener la última versión:  
    `git pull origin main`
3.  **Realizar cambios y Commit:** Añada sus modificaciones al área de preparación y registre el avance:  
    `git add index.html`
    `git commit -m "Descripción clara del cambio realizado"`
4.  **Subir al repositorio remoto:** `git push origin main`

---

## Flujo Seguido
El equipo ha implementado un flujo de trabajo colaborativo en Git enfocado en la entrega de incrementos de software:

* **Flujo Lineal y Colaborativo:** Se inició con un commit base que incluía el `index.html` inicial. Posteriormente, cada integrante añadió elementos (como nuevos `divs` de información) de manera secuencial.
* **Gestión de Merge:** En situaciones de trabajo paralelo, se utilizaron **merge commits** para integrar las versiones de los distintos desarrolladores tras realizar un `pull`.
* **Uso de Ramas (Features):** Para mantener un historial limpio y evitar conflictos en la rama principal, se utilizaron ramas de características (`git checkout -b feature/nombre`).
* **Integración Final:** Los cambios fueron integrados a la rama `main` mediante **Pull Requests**, permitiendo la revisión de código antes de la fusión final.