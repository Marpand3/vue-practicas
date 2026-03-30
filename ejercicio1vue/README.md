# Ejercicio 1 - Formulario de Automóvil en Vue

## 📦 Instalación

### Crear proyecto
npm create vite@latest ejercicio1vue -- --template vue

---

### Instalar dependencias
npm install

---

### Ejecutar proyecto
npm run dev

👉 Corre en:
http://localhost:5173/

---

## 🧩 Descripción del proyecto

Este proyecto consiste en un formulario para capturar datos de un automóvil.

Campos:
- Marca
- Modelo
- Año (mínimo 1900)
- Color
- Precio

---

## ⚙️ Funcionalidades

### 🔹 v-model
Se utiliza para vincular los inputs con el objeto `auto`.

---

### 🔹 Vista previa en tiempo real
Los datos se muestran automáticamente debajo del formulario.

---

### 🔹 Botón guardar
Muestra los datos en consola usando `console.log`.

---

### 🔹 Botón limpiar
Reinicia todos los campos del formulario.

---

## ✅ Validaciones

- El año no puede ser menor a 1900

---

## 🎯 Resultado

El usuario puede ingresar datos y verlos reflejados en tiempo real gracias a la reactividad de Vue.