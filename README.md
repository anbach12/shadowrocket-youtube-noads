# Shadowrocket – YouTube sin anuncios

Configuración para Shadowrocket (iOS) que quita los anuncios de la app de YouTube y YouTube Music.

El bloqueo usa el script **YouTube Enhance** de [Maasea/sgmodule](https://github.com/Maasea/sgmodule): Shadowrocket descifra las respuestas de YouTube y les quita los anuncios antes de que lleguen a la app.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `youtube-noads.conf` | Configuración completa. Úsala si no tienes otra config en Shadowrocket. |
| `youtube-noads.module` | Módulo. Úsalo si ya tienes tu propia config y solo quieres añadir el bloqueo. |


## Instalación

### 1. Importar
**Opción A – Configuración completa**
Shadowrocket → **Configuración** → **+** (arriba a la derecha) → pega:
```
https://raw.githubusercontent.com/anbach12/shadowrocket-youtube-noads/main/youtube-noads.conf
```
Luego tócala y elige **Usar configuración**.

**Opción B – Módulo**
Shadowrocket → **Configuración** → **Módulos** → **+** → pega:
```
https://raw.githubusercontent.com/anbach12/shadowrocket-youtube-noads/main/youtube-noads.module
```

### 2. Certificado HTTPS (obligatorio)
Sin esto los anuncios **no** se quitan.
1. Shadowrocket → Configuración → toca la ⓘ de la config activa → **Descifrado HTTPS** → actívalo.
2. **Generar nuevo certificado CA** → **Instalar certificado** → permitir la descarga.
3. iOS **Ajustes** → **Perfil descargado** → **Instalar**.
4. iOS **Ajustes → General → Información → Ajustes de confianza de certificados** → activa el certificado de Shadowrocket.

### 3. Activar
- Pantalla de inicio de Shadowrocket → **Enrutamiento global: Configuración** → enciende el interruptor.
- Cierra YouTube por completo (deslizar hacia arriba) y vuelve a abrirlo.

## Notas
- Funciona en la **app** de YouTube y YouTube Music. Los anuncios ya en caché pueden aparecer unos minutos.
- Si YouTube deja de cargar o vuelven los anuncios, actualiza la config/módulo (deslizar → Actualizar); YouTube cambia su API de vez en cuando y el script de Maasea se actualiza.
- Opciones del script (en el campo `argument`): `blockShorts` (ocultar Shorts), `blockUpload` (botón de subir), `captionLang` (código de idioma para traducir subtítulos, p. ej. `es`, u `off`).
- Mientras Shadowrocket esté activo, el tráfico de YouTube se descifra en tu propio teléfono. No compartas el certificado ni su contraseña.

## Instagram (experimental)
Módulo aparte, no toca el de YouTube:
```
https://raw.githubusercontent.com/anbach12/shadowrocket-youtube-noads/main/instagram-noads.module
```
Si Instagram deja de cargar el feed con el módulo activo, desactívalo.

Facebook y TikTok no están incluidos: sus apps no aceptan el certificado de Shadowrocket (certificate pinning), así que no se pueden limpiar sus anuncios desde aquí.
