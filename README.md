# 🖱️ Universal Toggle Right-Click (Laptop Compact Edition)

[![AutoHotkey v2](https://shields.io)](https://autohotkey.com)
[![Platform](https://shields.io)]()
[![Size](https://shields.io)]()
[![License](https://shields.io)]()

**Developed by © JE Studios & © Esmeiden Corp**

> *A universal external utility designed to solve one of the most annoying problems when gaming or working on laptops: the discomfort of holding down keys on compact keyboards and touchpads.*

*(Desplázate hacia abajo para leer la documentación completa en español 👇)*

---

## 📖 What is this tool?

This software emulates real hardware behavior to create a physical **Toggle Switch for your Right Mouse Button**. 

Instead of straining your fingers by constantly holding down the right-click button or touchpad corner, you simply press **`Left Alt`** once to lock the action in place, and press **`Left Alt`** again to release it. Because it operates as a system-wide general-purpose script, it adapts to any workflow:

* 🎮 **Gaming (Toggle Aim / ADS):** Lock your sights effortlessly in third-person or first-person shooters like *Metal Gear Solid V* without cramping your hand on a laptop touchpad.
* 📂 **File Management:** Hold right-click automatically while dragging heavy files or multiple folders across directories.
* 🎨 **Design & Editing:** Pan canvases, use contextual tools, or navigate 3D viewports comfortably without continuous finger pressure.

---

## ⚙️ Technical Specifications

| Feature | Specification | Purpose |
| :--- | :--- | :--- |
| **Footprint** | `1.24 MB` Standalone `.exe` | Consumes practically `0%` RAM and CPU in the background. |
| **Input Latency** | `30 ms` artificial delay | Mimics human finger actuation speed so games and Windows do not ignore commands for being too fast. |
| **Execution Level** | Auto-Administrator (`RunAs`) | Ensures demanding video games and elevated windows register virtual inputs without blocking them. |
| **UI & Feedback** | Minimalist Dark Mode + Audio | Clean dark interface accompanied by distinct system *Beeps* when toggled ON and OFF so you always know its state. |

---

## 🚀 How to Install & Use

1. **Download:** Go to the **[Releases](../../releases)** section on the right side of this page and download the latest `.exe` file (or download the `.ahk` source file directly from this repository).
2. **Launch:** Double-click the executable and accept the Windows User Account Control (Administrator) prompt.
3. **Toggle:** Press **`Left Alt`** once to lock Right-Click (`Hold`), and press **`Left Alt`** again to unlock (`Release`).

---

## ⚠️ Warnings & Support Notes (Read Before Using)

* **No Formal Mass Testing:** This tool was developed independently and artisanally. It has not undergone formal QA testing across all hardware configurations or Windows builds. Use it at your own discretion.
* **Antivirus / Windows SmartScreen False Positives:** Because the program requests Administrator privileges to inject virtual mouse inputs into Windows, SmartScreen or third-party antivirus software will likely flag it as an *"Unknown Publisher"*. The software is 100% transparent—the open-source `.ahk` script is hosted right here in this repository so anyone can inspect it with Notepad.
* **Troubleshooting & Lag:** The `.exe` is completely standalone and works out of the box. However, if you experience stuttering, stuck keys, or unexpected behavior on your Windows setup, we recommend downloading and installing the official **[AutoHotkey v2.0+](https://autohotkey.com)** runtime on your PC so native Windows libraries handle the script cleanly.

---
---

## 🇪🇸 Documentación Completa en Español

**Desarrollado por © JE Studios & © Esmeiden Corp**

### ¿De qué trata esta herramienta?
Este software es una utilidad externa y universal pensada para solucionar un problema muy molesto cuando se juega o se trabaja en laptops: **la falta de comodidad al usar el touchpad o teclados compactos**.

Lo que hace el programa es simular el comportamiento del hardware real para crear un interruptor (**Toggle**) en el **Clic Derecho** del mouse. Con solo presionar una vez la tecla **`ALT Izquierdo`**, la mira o la acción se queda clavada, y al volver a presionarla se suelta. Al ser un script de uso general, sirve para lo que quieras:

* 🎮 **Videojuegos:** Apuntar fijo en shooters como *Metal Gear Solid V* sin cansarte los dedos ni sufrir con el touchpad.
* 📂 **Gestión de archivos:** Mantener el clic presionado para arrastrar archivos pesados entre carpetas con total comodidad.
* 🎨 **Diseño y edición:** Mover lienzos o herramientas sin tener que hacer presión constante.

---

### ⚙️ Detalles Técnicos

* **Peso mínimo:** Compilado en un ejecutable (`.exe`) de solo **1,24 MB** que consume prácticamente el **0% de RAM y procesador**.
* **Respuesta real:** Incluye un retraso de **30 milisegundos** para imitar la velocidad de un dedo humano, evitando que el sistema o el juego ignoren el comando por ir demasiado rápido.
* **Permisos avanzados:** Se ejecuta automáticamente con privilegios de **Administrador** para asegurar que los videojuegos exigentes lean la tecla sin problemas.
* **Diseño limpio:** Cuenta con una ventana simple en **modo oscuro** y emite un pitido (**Beep**) al encenderse y apagarse para que sepas cuándo está activo.

---

### ⚠️ Advertencias y Notas de Soporte (Leer antes de usar)

* **Sin pruebas formales:** Esta herramienta fue desarrollada de forma independiente y artesanal. No se ha probado formalmente en un entorno masivo de diferentes sistemas operativos o hardware. Úsala bajo tu propio criterio.
* **Falsos positivos:** Al pedir permisos de administrador para mover las teclas virtuales de Windows, es muy probable que *SmartScreen* o tu antivirus te digan que el *"Autor es desconocido"*. El programa es transparente y el código está abierto en este mismo sitio para que cualquiera pueda revisarlo con el Bloc de notas.
* **En caso de fallas:** El programa es totalmente independiente y funciona directamente con el `.exe`. De todas formas, si experimentas tirones, bloqueos de teclas o algún error raro en tu Windows, se recomienda descargar e instalar oficialmente **[AutoHotkey v2.0 o superior](https://autohotkey.com)** en tu computadora para asegurar que las librerías nativas de Windows lean bien el script.

---

*© 2026 JE Studios & Esmeiden Corp. Código abierto de libre modificación y distribución para la comunidad.*
