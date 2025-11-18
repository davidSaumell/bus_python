# 🚌 Bus Python – Administrador de billetes de bus

Este es mi **primer repositorio hecho con Python**, un proyecto simple pero muy útil para practicar la programación en Python.

---

## ✨ ¿Qué hace este programa?

Este programa es un **administrador de billetes de bus** donde puedes:

- Crear buses con un **destino** y una **capacidad** definida  
- **Vender billetes** a los pasajeros  
- **Devolver billetes** si un pasajero cambia de idea  
- Ver el **estado actual** de cada bus (cuántos billetes están vendidos, cuánta capacidad queda, destino, etc.)

---

## 🔐 Inicio de sesión predeterminado

Para facilitar el uso, hay un usuario por defecto:

- **Usuario:** `admin`  
- **Contraseña:** `admin`

---

## 🧪 Cómo usarlo

1. Clona el repositorio:

   ```bash
   git clone https://github.com/davidSaumell/bus_python.git
   ```

2. Entra en la carpeta del proyecto:
   ```bash
   cd bus_python
   ```
3. Ejecuta el programa:
   ```bash
   python main.py
   ```
4. Una vez dentro, puedes utilizar las opciones disponibles para:
- Crear un nuevo bus
- Vender un billete
- Devolver un billete
- Consultar el estado de tus buses

## 📂 Estructura del proyecto

Aquí tienes un resumen de los archivos más importantes:

- `main.py`: punto de entrada del programa
- `bus.py`: lógica relacionada con los buses
- `billete.py`: clase para los billetes
- `cliente.py` y `usuario.py`: clientes y usuarios
- `login.py`: gestión del inicio de sesión
- `options.py`: menú de opciones para interactuar
