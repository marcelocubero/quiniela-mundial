# 🏆 Quiniela Mundial 2026

Quiniela web para el Mundial 2026 (USA · México · Canadá). Las personas se
inscriben con su nombre, pronostican el marcador de los **72 partidos de la fase
de grupos**, eligen al **campeón**, y compiten en una **tabla de posiciones** que
se actualiza en vivo a medida que cargás los resultados reales.

- **Marcador exacto** → 5 pts
- **Resultado acertado** (ganador/empate, sin el marcador exacto) → 2 pts
- **Campeón acertado** → 15 pts

Todo está en un único archivo: `index.html`.

---

## Dos formas de usarla

| | Modo local | Modo en vivo (recomendado) |
|---|---|---|
| Quién ve los pronósticos | Solo vos, en este navegador | Todos los participantes |
| Configuración | Ninguna | Firebase (gratis, ~10 min) |
| Sirve para una quiniela compartida | No | **Sí** |

La app **ya funciona en modo local** apenas la abrís, para que la pruebes. Para
una quiniela de verdad —donde la gente se inscribe y todos ven la misma tabla—
seguí el **Paso 2 (Firebase)**.

---

## Paso 1 — Publicar en GitHub Pages

1. Creá una cuenta en <https://github.com> (si no tenés).
2. Creá un repositorio nuevo, por ejemplo `quiniela-mundial`. Marcá **Public**.
3. Subí el archivo `index.html`:
   - Botón **Add file → Upload files**, arrastrá `index.html`, y **Commit changes**.
4. Andá a **Settings → Pages**.
5. En **Source** elegí **Deploy from a branch**, branch **main**, carpeta **/ (root)**, y **Save**.
6. Esperá 1–2 minutos. GitHub te muestra la URL pública, del tipo:

   ```
   https://TU-USUARIO.github.io/quiniela-mundial/
   ```

Esa es la dirección que vas a compartir. (El botón **"Copiar enlace para invitar"**
del pie de página copia exactamente esta URL.)

---

## Paso 2 — Activar el modo en vivo con Firebase (gratis)

Para que varias personas participen y compartan la misma tabla, necesitás una
base de datos en la nube. Firebase Firestore es gratuita para este uso.

### 2.1 Crear el proyecto
1. Entrá a <https://console.firebase.google.com> con tu cuenta de Google.
2. **Agregar proyecto** → ponele un nombre (ej. `quiniela-mundial`) → continuar.
   Podés desactivar Google Analytics.

### 2.2 Crear la base de datos
3. En el menú izquierdo: **Compilación → Firestore Database → Crear base de datos**.
4. Elegí una ubicación (ej. `nam5` o la más cercana) y **empezar en modo de prueba**.

### 2.3 Conectar la app web
5. En **Configuración del proyecto (⚙) → General**, bajá hasta **Tus apps** y tocá
   el ícono **Web `</>`**. Registrá la app (cualquier apodo).
6. Firebase te muestra un bloque `const firebaseConfig = { ... }`. **Copialo.**
7. Abrí `index.html`, buscá el bloque marcado y **pegá tus valores**:

   ```js
   const firebaseConfig = {
     apiKey: "AIza...",
     authDomain: "quiniela-mundial.firebaseapp.com",
     projectId: "quiniela-mundial",
     storageBucket: "quiniela-mundial.appspot.com",
     messagingSenderId: "1234567890",
     appId: "1:1234:web:abcd..."
   };
   ```
8. Volvé a subir `index.html` a GitHub (Upload files → reemplazar).

Cuando recargues la página vas a ver el cartel **🟢 En vivo**.

### 2.4 Reglas de seguridad
En **Firestore → Reglas**, pegá esto para una quiniela amistosa (cualquiera puede
inscribirse y leer la tabla; los resultados solo los carga quien tenga la clave de
organizador dentro de la app):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /jugadores/{id}  { allow read, write: if true; }
    match /meta/{doc}      { allow read, write: if true; }
  }
}
```

> Esto deja la base abierta a lectura/escritura, suficiente para una quiniela
> casual entre conocidos. Cuando termine la inscripción podés cambiar `write` a
> `false` en `/jugadores` para "cerrar" la quiniela. Para algo más serio se puede
> agregar autenticación, pero excede una quiniela amistosa.

---

## Paso 3 — Personalizar (opcional)

Dentro de `index.html`, cerca del inicio del `<script>`:

- **Clave de organizador** — cambiá `mundial2026` por una propia. Es lo que te
  permite abrir el panel **"Organizador"** (pie de página) para cargar los
  marcadores reales.

  ```js
  const ADMIN_KEY = "mundial2026";
  ```

- **Puntos** — ajustá si querés otro reparto:

  ```js
  const SCORING = { exact:5, outcome:2, champion:15 };
  ```

---

## Cargar los resultados (vos, como organizador)

1. Entrá a la quiniela con tu nombre.
2. Pie de página → **Organizador** → escribí tu clave.
3. Anotá el marcador final de cada partido. Se guarda solo y **recalcula las
   posiciones de todos en el momento**.
4. Al terminar la final, elegí el **campeón real** para sumar los 15 puntos.

---

## Preguntas frecuentes

**¿Cada quién necesita instalar algo?** No. Solo abren el enlace en el celular o
la compu.

**¿Pueden editar sus pronósticos?** Sí, mientras vos no hayas cargado el resultado
de ese partido. El consejo es cerrar cada jornada cargando los resultados a tiempo.

**¿Se puede entrar desde otro dispositivo con el mismo nombre?** La sesión se
guarda por dispositivo. Si alguien cambia de teléfono, se inscribe de nuevo (puede
quedar repetido en la tabla). Para una quiniela casual no suele ser problema.

**Datos del torneo:** grupos y emparejamientos según el sorteo oficial de la FIFA
del 5 de diciembre de 2025. Las fechas mostradas son del día de juego en sede
americana; confirmá horarios exactos en fifa.com.
