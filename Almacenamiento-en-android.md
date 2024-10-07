# Almacenamiento con Kivy

### Para almacenar archivos en un dispositivo móvil Android, el proceso es un poco diferente debido a las restricciones y la estructura del sistema de archivos en Android. En lugar de usar rutas de archivos del sistema operativo como en un entorno de escritorio, debes usar rutas específicas de Android, puedes usar la biblioteca os de Python junto con la biblioteca android de Kivy o jnius para acceder a las rutas de almacenamiento específicas de Android.

## Uso de os en Android
Kivy es un framework de código abierto para el desarrollo de aplicaciones multitáctiles. Está diseñado para ser multiplataforma, lo que significa que puedes escribir tu código una vez y ejecutarlo en múltiples plataformas, incluyendo Windows, macOS, Linux, Android e iOS.

## Características principales de Kivy:
Multiplataforma: Kivy permite desarrollar aplicaciones que pueden ejecutarse en múltiples sistemas operativos sin cambios en el código.
Interfaz de usuario rica: Kivy proporciona una amplia gama de widgets y controles para crear interfaces de usuario atractivas y funcionales.
Soporte multitáctil: Kivy está diseñado para soportar gestos multitáctiles, lo que lo hace ideal para aplicaciones móviles y de pantalla táctil.
Gráficos acelerados por hardware: Kivy utiliza OpenGL ES 2 para renderizar gráficos, lo que permite un rendimiento rápido y fluido.


## Ejemplo con Kivy
Si estás usando Kivy para desarrollar tu aplicación, puedes usar la siguiente aproximación para guardar el archivo JSON en el almacenamiento interno de la aplicación:


**import json**
**import os**
**from kivy.utils import platform**

**# Verificar si estamos en un dispositivo Android**
**if platform == 'android':**
    **from android.storage import app_storage_path**
    **data_folder = app_storage_path()**
**else:**
    **data_folder = os.path.join(os.getcwd(), 'Data')**

**# Crear la carpeta si no existe**
**os.makedirs(data_folder, exist_ok=True)**

**# Definir la ruta del archivo JSON**
**json_file_path = os.path.join(data_folder, 'horario.json')**

**# Guardar el archivo JSON**
**horario_json = json.dumps(horario_final, ensure_ascii=False, indent=2)**
**with open(json_file_path, 'w', encoding='utf-8') as json_file:**
    **json_file.write(horario_json)**

**print(f"Archivo JSON guardado en: {json_file_path}")**


