# Strength Plan

Cuaderno personal de entrenamiento y nutrición: rutina por sesiones con registro de series, menú semanal con macronutrientes, micronutrientes y precios, peso diario, medidas, fotos de progreso, revisión semanal y exportación a Excel.

**[Abrir la app →](https://mariacivica.github.io/strength-plan/)** · [Read in English](README.md)

La interfaz está en español; el código, los comentarios y la documentación técnica, en inglés.

## Funcionalidades

- **Hoy**: peso y pasos del día, sesión que toca, comidas para marcar, extras (bebidas, comer fuera) y total del día frente al objetivo.
- **Entreno**: una ficha por sesión con series, rangos de repeticiones y notas. Muestra lo que levantaste la última vez y avisa cuándo subir el peso (doble progresión).
- **Comida**: menú semanal de cada fase, recetas con gramos, macronutrientes, micronutrientes y coste, gráfico redondo del reparto del día y lista de la compra con precios.
- **Progreso**: gráfica de peso (cada día y media de 7 días), medidas con el cambio desde el inicio y fotos.
- **Revisión semanal**: medias de la semana, cumplimiento, mejores series y cómo te has sentido, con un resumen para copiar.
- **Exportar a Excel**: libro con hojas de resumen, diario, entrenos, medidas, revisiones y menú.
- **Fases por fecha**: afinar, mantenimiento en Navidad y recomposición, cada una con su objetivo de calorías y su menú.
- **Instalable**: se puede añadir a la pantalla de inicio del móvil.

## Cuentas y sincronización con Google Drive

Igual que en [Iterum](https://github.com/mariacivica/quiz-trainer):

- **Sin iniciar sesión**, los datos se guardan solo en ese navegador (`localStorage`).
- **Al iniciar sesión con Google**, se guardan también en un archivo (`strength-plan-sync.json`) en la **carpeta oculta de la app en tu Google Drive** (`appDataFolder`). Solo esta app puede verla y no aparece entre tus archivos. Las fotos de progreso también se guardan ahí.
- **Sincronización _local-first_**: cada dispositivo trabaja con su copia local y la sincroniza con Drive 3 segundos después de cada cambio y al volver a la pestaña. Si dos dispositivos cambian el mismo registro, gana el cambio más reciente.
- El token de acceso solo vive en memoria y dura una hora; cuando caduca, el botón de la cabecera pide pulsar para seguir sincronizando.
- **Cerrar sesión** quita los datos del dispositivo; siguen en tu Drive.

La app solo pide `drive.appdata` y `userinfo.email`. Reutiliza el cliente OAuth de Iterum, porque las dos apps se sirven desde `https://mariacivica.github.io`, que ya es un origen autorizado.

## Ejecutar en local

```bash
python3 -m http.server 8000
# abre http://localhost:8000
```

El inicio de sesión con Google solo funciona en orígenes autorizados, así que en local los datos se guardan solo en el navegador.

## Licencia

[MIT](LICENSE)
