[English](README.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [Español](README.es.md) | [Français](README.fr.md)

<p align="center"><img src="docs/polypop-logo.png" alt="PolyPop!" height="48"></p>

# PolyPop! Converter

Un convertidor ligero de proyectos 3D para PolyPop!. Exporta proyectos `.polypop` a FBX con mallas, UV, materiales y texturas.

- **Versión:** 0.0.1
- **Sistema operativo:** Windows 10 / 11 (64 bits)
- **Entrada / salida:** `.polypop` (formato 1, esquema 1) a `.fbx` (binario 7400)

### [**Descargar para Windows**](../../releases/latest)

![Captura de pantalla](docs/screenshot.png)

## 1. Acerca de PolyPop! Converter

PolyPop! Converter es un programa independiente para Windows que convierte un proyecto de PolyPop! (`.polypop`) en un archivo FBX real que puedes abrir en Blender y otras herramientas 3D. Funciona totalmente sin conexión en tu equipo. No edita ni sube tu proyecto.

## 2. Características

- Escribe directamente un FBX binario real (versión 7400). No hace falta Blender, FBX SDK ni otra herramienta para convertir.
- Lee `.polypop` formato 1 / esquema 1 (Zstandard o sin comprimir) y comprueba las dos sumas SHA-256. Otras versiones se rechazan con un mensaje claro.
- Exporta vértices de malla, triángulos, normales guardadas, UV por esquina, nombres de objeto, posición, rotación, tamaño, pivotes, grupos y jerarquía, colores de objeto, colores por cara, materiales y texturas RGBA.
- Las texturas se guardan como PNG en su resolución original con alfa directo y el FBX las referencia con una ruta relativa.
- Vista previa 3D real con órbita, desplazamiento, zoom, encuadre automático, malla de alambre y restablecer cámara. La información del modelo procede del archivo.
- Conversión en segundo plano con nueve pasos de progreso, cancelación, tiempo transcurrido y mensajes de error. La salida se verifica tras escribirla. Una conversión fallida o cancelada no deja salida.
- Pregunta antes de reemplazar una exportación anterior. Nunca modifica el proyecto de origen.
- Seis idiomas: 한국어, 简体中文, 日本語, English, Español, Français.

## 3. Descarga

Descarga el último `PolyPop-Converter-vX.Y.Z-Windows-x64.zip` desde la [página de Releases](../../releases/latest). La versión también incluye `SHA256SUMS.txt` para comprobar la descarga.

## 4. Requisitos del sistema

- Windows 10 o Windows 11, 64 bits
- Unos 400 MB de espacio libre para el programa
- No se necesita conexión a Internet ni otro software para convertir
- Blender no es obligatorio. Úsalo (u otro importador de FBX) solo para abrir el resultado

## 5. Instalación

1. Descarga el ZIP y, si quieres, compara su SHA-256 con `SHA256SUMS.txt` (`Get-FileHash .\archivo.zip`).
2. Extrae el ZIP en cualquier carpeta.
3. Ejecuta `PolyPopConverter.exe`. No hay instalador.
4. El programa no está firmado digitalmente. Windows SmartScreen puede mostrar "Windows protegió su PC". Si lo descargaste de la página oficial de Releases, elige "Más información" y "Ejecutar de todas formas".

## 6. Inicio rápido

1. Inicia `PolyPopConverter.exe`.
2. Arrastra un archivo `.polypop` a la ventana o elige Buscar archivos.
3. Revisa la vista previa y la información del modelo.
4. Elige la carpeta de salida y el nombre de archivo, y ajusta los ajustes si es necesario.
5. Pulsa Convertir a FBX. Cuando diga Completado, elige Abrir carpeta de salida.
6. En Blender usa Archivo > Importar > FBX y elige `NombreProyecto/NombreProyecto.fbx`. Mantén la carpeta `Textures` junto al FBX.

## 7. Ajustes de exportación

| Ajuste | Valor por defecto | Descripción |
| --- | --- | --- |
| Formato de salida | FBX | Fijo. FBX binario 7400. |
| Carpeta de salida | Documentos\PolyPop Converter | Dentro se crea una carpeta con el nombre del archivo. |
| Nombre de archivo | Nombre del proyecto | Nombre del `.fbx` y de su carpeta. Los caracteres no válidos en Windows se reemplazan. |
| Escala | 1 | Multiplica las posiciones. 1 mantiene 1 stud = 1 unidad FBX. |
| Eje arriba / Eje adelante | Y / -Z | Fijos según la convención de Roblox. Se muestran desactivados. |
| Conservar jerarquía | Activado | Los grupos pasan a ser nodos padre. |
| Conservar pivote | Activado | El pivote de cada objeto se guarda como pivote de rotación FBX. La geometría no se mueve. |
| Exportar normales | Activado | Escribe las normales de esquina guardadas. |
| Exportar UV | Activado | Escribe las coordenadas UV por esquina (V invertida una sola vez para FBX). |
| Exportar materiales | Activado | Un material por objeto con color y transparencia, más colores de vértice por cara. |
| Exportar texturas | Activado | Escribe PNG en `Textures/` y los enlaza con los materiales. |
| Triangular | Activado | Siempre activado. Se muestra desactivado. |
| Incrustar texturas | Desactivado | No disponible en v0.0.1. Se muestra desactivado. |
| Formato / resolución de textura | PNG / Original | Fijos. |

Estructura de salida: `NombreProyecto/NombreProyecto.fbx`, `NombreProyecto/Textures/Material_001.png` …, `NombreProyecto/conversion_report.json`.

## 8. Idiomas compatibles

Coreano, chino simplificado, japonés, inglés, español y francés. En el primer inicio se usa el idioma de Windows si es compatible; si no, inglés. Cámbialo en Ajustes: se aplica al instante y se guarda en tu equipo.

## 9. Limitaciones conocidas

- Solo se admite `.polypop` formato 1 con esquema 1. Otras versiones se rechazan.
- Los ejes (Y arriba, -Z adelante), las texturas PNG y la resolución original son fijos. Triangular está siempre activado e Incrustar texturas no está disponible.
- Las texturas de línea base de borrado (erase-baseline) permanecen en el proyecto y no se exportan como imágenes.
- Blender convierte los colores de vértice del FBX de sRGB a lineal al importar, por lo que pueden verse más oscuros. El FBX guarda los valores originales.
- El programa no está firmado digitalmente (véase Instalación).
- La vista previa 3D muestra colores de objeto y texturas, pero no los colores por cara.

## 10. Solución de problemas

- **"Versión de formato de archivo no compatible"**: El archivo se creó con otra versión del formato de PolyPop!. Solo se admite la versión 1.
- **"El archivo está dañado" o errores de suma de comprobación**: El archivo se modificó o se cortó. Vuelve a exportar el proyecto desde PolyPop!.
- **Faltan texturas en Blender**: Mantén la carpeta `Textures` junto al FBX y no cambies el nombre de los PNG.
- **La vista previa 3D está vacía o negra**: Actualiza el controlador gráfico. La vista previa necesita WebGL.
- **Aviso de Windows SmartScreen**: El programa no está firmado. Consulta Instalación.

## 11. Informar de errores

Abre una [incidencia](../../issues) e indica la versión del programa, lo que hiciste, el mensaje mostrado y, si puedes, `conversion_report.json`. No adjuntes proyectos privados a menos que quieras compartirlos.

## 12. Licencia y avisos de terceros

Copyright (c) PolyPop!. Todos los derechos reservados. El código fuente del convertidor no se publica. Los componentes de terceros se enumeran en `THIRD_PARTY_NOTICES.txt`.
