# Veterinaria React

Sistema web para administrar una veterinaria: clientes, mascotas, citas, servicios y empleados.

**Tecnologías:** React con Vite, Tailwind CSS, Express y MySQL.

## Instalación

1. Crea la base de datos con el script incluido en `instalaciones y bd.txt`.
2. Inicia el backend, en el puerto 3001:

   ```bash
   cd veterinaria-backend
   npm install
   cp .env.example .env   # completa tu usuario y contraseña de MySQL
   npm run dev
   ```

3. En otra terminal, inicia el frontend:

   ```bash
   cd veterinaria-frontend
   npm install
   npm run dev
   ```
