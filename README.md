#  Sistema de Gestión de Biblioteca

// Integrantes del grupo

- Ferrau Lucía
- Aquino Nicolás
- Ramírez Oriana

// Comisión

**K 1.3**

// Descripción general del sistema

El Sistema de Gestión de Biblioteca es una aplicación desarrollada en Python que permite administrar el funcionamiento básico de una biblioteca mediante una interfaz de consola.

Entre sus principales funcionalidades se encuentran:

- Registro de usuarios.
- Registro de libros.
- Gestión de préstamos y devoluciones.
- Cálculo de multas por retraso en la devolución.
- Almacenamiento de la información en archivos de texto para conservar los datos entre ejecuciones.

Este proyecto fue desarrollado aplicando conceptos de programación como funciones, listas, manejo de archivos, estructuras de control y validación de datos.

// Instrucciones de ejecución

// Requisitos

- Python 3.10 o superior.

 Pasos para ejecutar el programa

1. Clonar el repositorio:

```bash
git clone https://github.com/luciaferrau18-beep/NOMBRE-DEL-REPOSITORIO.git
```

2. Ingresar a la carpeta del proyecto:

```bash
cd NOMBRE-DEL-REPOSITORIO
```

3. Ejecutar el programa:

```bash
python main.py
```

Estructura del proyecto

```
.
├── main.py
├── README.md
└── registros/
    ├── usuarios.txt
    ├── libros.txt
    └── prestamos.txt
```

// Observaciones

Los archivos de la carpeta `registros` almacenan la información de usuarios, libros y préstamos, permitiendo conservar los datos entre distintas ejecuciones del sistema.
