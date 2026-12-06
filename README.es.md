# 🎨 MoreThemes

**Español** · [English](README.md)

Una extensión para **AUTOMATIC1111 (stable-diffusion-webui)** que le cambia la cara a la interfaz. Trae **8 temas** con colores, fuentes y fondos animados propios, y los cambias con un botón flotante, sin reiniciar nada.

No tiene código Python ni se conecta a internet para funcionar (salvo las fuentes, más abajo). Son solo dos archivos: un `style.css` y un `morethemes.js`.

---

## ✨ Qué te trae

- 🏞️ **8 temas** + la opción **Original** para volver a la interfaz de siempre.
- 💫 **Fondos animados** distintos en cada tema.
- 🛎️ Un **efecto al pulsar Generate** (una ráfaga de partículas que cambia según el tema).
- 🛎️ El botón **Generate** con un pulso suave y un brillo que lo cruza al pasar el ratón.
- 🗂️ Efecto propio al pasar el ratón por las **tarjetas de LoRA** y de redes extra.
- 💾 Tu elección **se recuerda** la próxima vez que abras la interfaz.

## 🖌️ Los temas

| Tema | Cómo es |
|---|---|
| **Cyber** | Estilo synthwave: sol rosa, suelo de rejilla en perspectiva, escáner y líneas de datos. |
| **Neon** | Resplandores de neón, partículas que suben y líneas tipo monitor CRT. |
| **Pixel** | Atardecer en pixel art, animaciones "a saltos" y fuente retro. |
| **Astro** | Estrellas que se mueven y cometas. |
| **System** | Aspecto técnico tipo HUD: rejilla, radar y marcas de datos. |
| **Anime** | Noche con luna, torii y pétalos de sakura cayendo. Es el único con bloques claros. |
| **Chill** | Atardecer violeta con luna rosa, burbujas de luz y ondas de color. |
| **Ghost** | Niebla marina, orbes flotantes y destellos fantasmales. |

## 🔍 Los detalles, uno a uno

💫 **Fondos animados.** Cada tema tiene su fondo, con capas que se mueven (estrellas que parpadean, nubes, pétalos, radar, niebla...). Van detrás de la interfaz y no interfieren con los clics.

🛎️ **Botón Generate.** Con un tema activo, el botón late suavemente y, al pasar el ratón, le cruza un brillo. Mientras generas (cuando aparecen *Interrupt* y *Skip*) esos efectos se apagan para no distraerte. *Interrupt* y *Skip* también toman los colores del tema.

🛎️ **Ráfaga al pulsar Generate.** Sale una explosión de partículas desde el botón y cada tema tiene la suya: líneas de datos (Cyber), chispas (Neon), confeti de cuadrados (Pixel), polvo estelar (Astro), esquinas que se cierran como una mira (System), destellos en forma de estrella (Anime), burbujas (Chill) y orbes difusos (Ghost).

🗂️ **Tarjetas de LoRA y redes extra.** Al pasar el ratón, la tarjeta sube un poco y aparece un efecto del tema (barra de escáner, parpadeo de neón, disolución en cuadrícula, reflejo, bruma...).

💾 **Letra de los cuadros de texto.** Los prompts (y los cuadros de texto de las pestañas de generación, Extras y PNG Info) **mantienen la fuente original de A1111**, para que lo que escribes se lea siempre bien. La fuente del tema se aplica al resto de la interfaz.

😔 **Si tu sistema tiene el movimiento reducido** (por ejemplo, desactivadas las animaciones en Windows), todas las animaciones se apagan y la interfaz queda estática, pero con los colores del tema.

---

## ✅ Compatibilidad

| Motor | Versión | Estado |
|---|---|---|
| **AUTOMATIC1111** | 1.9.3 (Gradio 3.41.2) | ✅ Probado |
| **AUTOMATIC1111** | 1.8.0 – 1.9.2, y cualquiera posterior a la 1.9.3 | 🟡 Debería funcionar (sin probar) |
| **AUTOMATIC1111** | Anteriores a la 1.8.0 | ⚠️ Puede dar problemas |
| **Forge Neo** | Gradio 4.40.0 | ❓ Sin probar, no garantizado |
| **ComfyUI** | Cualquiera | ❌ No compatible |

**AUTOMATIC1111.** MoreThemes se ha probado en la versión **1.9.3**, que usa **Gradio 3.41.2**. Debería ser compatible también con la **1.8.0 y superiores**. En versiones anteriores puede haber problemas de compatibilidad, y **no hay planes** de adaptar la extensión a versiones inferiores a la 1.8.0.

**Forge Neo.** No se ha probado. La compatibilidad **no está garantizada**, porque Forge Neo usa Gradio **4.40.0**, bastante distinto del que se tuvo en cuenta al crear MoreThemes. Es posible que la extensión funcione, pero no se puede asegurar.

**ComfyUI.** MoreThemes **no es compatible** con ComfyUI.

---

## 📦 Instalación

**Desde la propia interfaz (lo más fácil):**

1. Abre A1111 y ve a la pestaña **Extensions**.
2. Entra en **Install from URL**.
3. En *URL for extension's git repository* pega la dirección de este repositorio de GitHub.
4. Pulsa **Install**.
5. Ve a **Installed** y pulsa **Apply and restart UI** (o reinicia A1111 del todo).

**A mano:**

1. Descarga este repositorio (botón verde **Code → Download ZIP**) y descomprímelo.
2. Pon la carpeta dentro de `stable-diffusion-webui/extensions/`.
3. Reinicia A1111.

> 💡 La primera vez, reinicia A1111 de verdad y recarga el navegador con **Ctrl + F5**. "Reload UI" a veces no basta para que cargue el JavaScript nuevo.

---

## 🕹️ Cómo se usa

1. Abajo a la derecha verás un **botón redondo con un pincel**. Está siempre visible, aunque hagas scroll.
2. Púlsalo y se abre un menú con todos los temas. Cada uno muestra una franjita con sus colores.
3. Haz clic en el que quieras: se aplica al momento. El menú **no se cierra** al elegir, así puedes probar varios seguidos.
4. Para cerrarlo, pulsa otra vez el pincel o la tecla **Esc**.
5. Para volver a como estaba todo, elige **Original**.

Tu elección se guarda en **tu navegador**, no en el servidor. Si abres A1111 desde otro navegador u otro dispositivo, tendrás que elegir el tema allí también.

---

## 🗑️ Desinstalar

Desinstalar MoreThemes es simplemente borrar su carpeta:

1. **Cierra la WebUI** (cierra la ventana de la consola o detén el proceso).
2. Ve a `stable-diffusion-webui/extensions/` y **borra la carpeta de MoreThemes** (tendrá el nombre que le salió al instalarla).
3. **Vuelve a iniciar la WebUI.** Verás que no podrás cambiar el fondo que viene por defecto.

---

## 🛠️ Si algo no funciona

- **No veo el botón del pincel o no cambia nada:** reinicia A1111 por completo y recarga con **Ctrl + F5**. Si sigue igual, abre las herramientas del navegador (F12) y mira la pestaña *Console* por si hay errores.
- **Cambié algo en los archivos y no se nota:** igual, Ctrl + F5, y si no, reinicia A1111.
- **Quiero quitarlo:** elige **Original** en el menú para desactivar los temas, o borra la carpeta de la extensión y reinicia.

## 📄 Licencia

Este proyecto está bajo la licencia **MIT**. Puedes usarlo, modificarlo y compartirlo como quieras, pero **mantén el aviso de copyright y los créditos del autor**. Consulta el archivo [LICENSE](LICENSE).

El software se ofrece "tal cual", sin garantías de ningún tipo.

## 💜 Créditos

Creado por **Trojan Creations**. Gracias por usar la extensión :)
