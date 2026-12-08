[English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [Español](README.es.md) | [Français](README.fr.md)

<p align="center"><img src="docs/polypop-logo.png" alt="PolyPop!" height="48"></p>

# PolyPop! Converter

Un convertidor de proyectos 3D ligero para PolyPop!. Exporta proyectos `.polypop` a FBX con mallas, UV, materiales y texturas.

- **Versión:** 0.0.2
- **Entrada / salida:** `.polypop` (formato 1, esquema 1) a `.fbx` (binario 7400)

![Captura de pantalla](docs/screenshot.png)

## 1. Acerca de PolyPop! Converter

PolyPop! Converter convierte un proyecto de PolyPop! (`.polypop`) en un archivo FBX real que puedes abrir en Blender y otras herramientas 3D. Funciona completamente sin conexión en tu ordenador. No edita ni sube tu proyecto.

## 2. Plataformas y descargas

| Plataforma | Archivo | Estado |
| --- | --- | --- |
| Windows 10 / 11, 64 bits (x64) | `PolyPop-Converter-v0.0.2-Windows-x64.zip` | **Compatible oficialmente** |
| Linux, 64 bits (x64) | `PolyPop-Converter-v0.0.2-Linux-x64.AppImage` | **Compatible oficialmente** |
| macOS, Apple silicon (arm64) | `PolyPop-Converter-v0.0.2-macOS-arm64.dmg` | **Compatible oficialmente** (sin notarizar) |
| macOS, Intel (x64) | `PolyPop-Converter-v0.0.2-macOS-x64.dmg` | Experimental (compilado, no probado en un equipo real) |
| Linux, ARM64 (arm64) | `PolyPop-Converter-v0.0.2-Linux-arm64.AppImage` | Experimental (compilado, no probado en un equipo real) |

**Compatible oficialmente** significa que el paquete se compiló, se inició y convirtió un `.polypop` con un nombre que no es ASCII a FBX en un ejecutor de compilación real. **Experimental** significa que se compiló pero no se ejecutó. Los paquetes experimentales pueden fallar, así que haz una copia de tus proyectos `.polypop` antes de convertir.

Descarga los archivos desde la [página de Releases](../../releases/latest). `SHA256SUMS.txt` contiene la suma SHA-256 de cada archivo.

## 3. Características

- Escribe un FBX binario real (versión 7400) directamente. No se necesita Blender, el SDK de FBX ni otra herramienta para convertir.
- Lee `.polypop` formato 1 / esquema 1 (Zstandard o sin comprimir) y verifica ambas sumas SHA-256. Otras versiones se rechazan con un mensaje claro.
- Exporta vértices, triángulos, normales guardadas, UV por esquina, nombres de objetos, posición, rotación, tamaño, pivotes, grupos y jerarquía, colores de objeto, colores por cara, materiales y texturas RGBA.
- Las texturas se escriben como PNG en su resolución original, con alfa sin premultiplicar, y el FBX las referencia por ruta relativa.
- Vista previa 3D en tiempo real con órbita, desplazamiento, zoom, encuadre automático, Wireframe y Reset Camera. La información del modelo viene del archivo.
- Conversión en segundo plano con nueve pasos de progreso, cancelación, tiempo transcurrido y mensajes de error. La salida se verifica tras escribirla. Una conversión fallida o cancelada no deja archivos.
- Pide confirmación antes de reemplazar una exportación anterior. Nunca modifica el proyecto de origen.
- Seis idiomas: 한국어, 简体中文, 日本語, English, Español, Français.

## 4. Requisitos del sistema

- **Windows:** Windows 10 o Windows 11, 64 bits
- **macOS:** probado en macOS 15 (Apple silicon para el archivo arm64, Intel para el x64). Las versiones anteriores no se han probado.
- **Linux:** una distribución de 64 bits con entorno de escritorio y FUSE 2 para ejecutar AppImage (ver abajo)
- Unos 400 MB de espacio libre para el programa
- No se necesita conexión a Internet ni otro software para convertir
- Blender no es necesario. Usa Blender (o cualquier importador FBX) solo para abrir el resultado

## 5. Instalación

### Windows

1. Descarga `PolyPop-Converter-v0.0.2-Windows-x64.zip` y, si quieres, compara su SHA-256 con `SHA256SUMS.txt` (`Get-FileHash .\file.zip`).
2. Extrae el ZIP en cualquier carpeta.
3. Ejecuta `PolyPop Converter.exe`. No hay instalador.
4. El programa no tiene firma de código. Windows SmartScreen puede mostrar "Windows protegió su PC". Elige "Más información" y luego "Ejecutar de todas formas".

### macOS

1. Abre el `.dmg` que corresponda a tu Mac (arm64 para Apple silicon, x64 para Intel). Puedes ver tu chip en menú Apple > Acerca de este Mac.
2. Arrastra **PolyPop Converter** a la carpeta Aplicaciones.
3. La aplicación no está notarizada por Apple. La primera vez, haz Control-clic sobre la app, elige **Abrir** y luego **Abrir** de nuevo. Si macOS sigue diciendo que la app está dañada, ejecuta lo siguiente en Terminal y vuelve a intentarlo:
   `xattr -dr com.apple.quarantine "/Applications/PolyPop Converter.app"`

### Linux

1. Descarga el `.AppImage` para tu equipo (x64 para la mayoría de PC, arm64 para equipos ARM).
2. Hazlo ejecutable y ábrelo:
   `chmod +x PolyPop-Converter-v0.0.2-Linux-x64.AppImage` y luego `./PolyPop-Converter-v0.0.2-Linux-x64.AppImage`
3. Si indica que falta FUSE, instala FUSE 2 (`sudo apt install libfuse2` en Ubuntu 22.04, `sudo apt install libfuse2t64` en Ubuntu 24.04), o ejecútalo sin FUSE: `./PolyPop-Converter-v0.0.2-Linux-x64.AppImage --appimage-extract-and-run`

## 6. Inicio rápido

1. Inicia el programa.
2. Arrastra un archivo `.polypop` a la ventana o elige Examinar archivos.
3. Revisa la vista previa y la información del modelo.
4. Elige la carpeta de salida y el nombre de archivo, y ajusta la configuración si lo necesitas.
5. Pulsa Convertir a FBX. Cuando diga Completado, elige Abrir carpeta de salida.
6. En Blender usa Archivo > Importar > FBX y selecciona `ProjectName/ProjectName.fbx`. Mantén la carpeta `Textures` junto al FBX.

## 7. Ajustes de exportación

| Ajuste | Por defecto | Descripción |
| --- | --- | --- |
| Formato de salida | FBX | Fijo. FBX binario 7400. |
| Carpeta de salida | Documentos\PolyPop Converter | Dentro se crea una carpeta con el nombre del archivo. |
| Nombre de archivo | Nombre del proyecto | Nombre del `.fbx` y de su carpeta. Los caracteres no válidos se reemplazan. |
| Escala | 1 | Multiplica las posiciones. 1 mantiene 1 stud = 1 unidad FBX. |
| Eje arriba / Eje adelante | Y / -Z | Fijado a la convención de Roblox. Se muestra deshabilitado. |
| Conservar jerarquía | Activado | Los grupos se convierten en nodos padre. |
| Conservar pivote | Activado | El pivote de cada objeto se guarda como pivote de rotación FBX. La geometría no se mueve. |
| Exportar normales | Activado | Escribe las normales de esquina guardadas. |
| Exportar UV | Activado | Escribe las coordenadas UV por esquina (V invertida una vez para FBX). |
| Exportar materiales | Activado | Un material por objeto con color y transparencia, más colores de vértice por cara. |
| Exportar texturas | Activado | Escribe archivos PNG en `Textures/` y los vincula a los materiales. |
| Triangular | Activado | Siempre activado. Se muestra deshabilitado. |
| Incrustar texturas | Desactivado | No disponible en esta versión. Se muestra deshabilitado. |
| Formato / resolución de textura | PNG / Original | Fijo. |

Estructura de salida: `ProjectName/ProjectName.fbx`, `ProjectName/Textures/Material_001.png` ..., `ProjectName/conversion_report.json`.

## 8. Idiomas compatibles

Coreano, chino simplificado, japonés, inglés, español y francés. El programa usa el idioma del sistema si es compatible; si no, usa inglés. Puedes cambiarlo en Ajustes; se aplica de inmediato y se guarda en tu ordenador.

## 9. Limitaciones conocidas

- Solo se admite `.polypop` formato 1 con esquema 1. Otras versiones se rechazan.
- Los ejes (Y arriba, -Z adelante), las texturas PNG y la resolución original están fijados. Triangular siempre está activado. Incrustar texturas no está disponible.
- Las texturas de borrado de base permanecen en el proyecto y no se exportan como imágenes.
- Blender convierte los colores de vértice FBX de sRGB a lineal al importarlos, por lo que pueden verse más oscuros allí. El FBX guarda los valores originales.
- El programa no tiene firma de código ni notarización (ver Instalación).
- La vista previa 3D muestra colores de objeto y texturas, pero no colores por cara.
- El texto "Acerca de" de los Ajustes de esta versión todavía muestra la versión 0.0.1. El programa es la versión 0.0.2.

## 10. Solución de problemas

- **"Versión de formato de archivo no compatible"**: El archivo se creó con otra versión de formato de PolyPop!. Solo se admite la versión 1.
- **"El archivo está dañado" o errores de suma de comprobación**: El archivo se modificó o se cortó. Vuelve a exportar el proyecto desde PolyPop!.
- **Faltan texturas en Blender**: Mantén la carpeta `Textures` junto al FBX y no cambies el nombre de los PNG.
- **La vista previa 3D está vacía o negra**: Actualiza el controlador de gráficos. La vista previa necesita WebGL.
- **Aviso de SmartScreen de Windows**: El programa no está firmado. Consulta Instalación.
- **macOS dice que la app está dañada**: Consulta los pasos de macOS en Instalación.
- **El AppImage de Linux no arranca**: Instala FUSE 2 o usa `--appimage-extract-and-run`. Consulta Instalación.

## 11. Informes de errores

Abre un [issue](../../issues) e incluye la versión del programa, tu sistema operativo, lo que hiciste, el mensaje mostrado y, si puedes, `conversion_report.json`. No adjuntes proyectos privados a menos que estés de acuerdo en compartirlos.

## 12. Licencia y avisos de terceros

Copyright (c) PolyPop!. All rights reserved. El código fuente del convertidor no se publica. Los componentes de terceros están enumerados en `THIRD_PARTY_NOTICES.txt`.
