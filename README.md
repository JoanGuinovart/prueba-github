<div align="center">

# 🤖 Taller de Git y GitHub · URBOTS

**De no saber qué es Git a enviar tu primer Pull Request en una tarde.**

[![Git](https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/downloads)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/signup)
[![GitHub Desktop](https://img.shields.io/badge/GitHub_Desktop-7030A0?style=for-the-badge&logo=github&logoColor=white)](https://desktop.github.com/download/)
[![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logoColor=white)](https://code.visualstudio.com/download)

[📊 Presentación (PDF)](presentacion/Taller_Git_GitHub_URBOTS.pdf) ·
[📥 Presentación (PowerPoint)](presentacion/Taller_Git_GitHub_URBOTS.pptx) ·
[🙋 Fichas de participantes](participantes/) ·
[🔀 Pull Requests](../../pulls)

</div>

---

## 👋 Bienvenida/o

Este repositorio es el **campo de pruebas** de los talleres de Git y GitHub de **URBOTS**, la Asociación de Robótica de la URV.
Aquí puedes equivocarte sin miedo: para eso está. La rama `main` está protegida, así que es imposible romper nada 😉

> [!TIP]
> ¿Llegas tarde o te has perdido? Abre la [presentación en PDF](presentacion/Taller_Git_GitHub_URBOTS.pdf): cada paso tiene capturas con círculos, flechas y números.

## 🗺️ Qué vamos a hacer

El taller va de lo más sencillo a lo más visual: **primero en local, después en GitHub y al final con botones**.

| # | Bloque | Dónde | Qué aprendes |
|:-:|---|:-:|---|
| 1 | ¿Qué son Git y GitHub? | 💡 | Repositorio, commit, rama, remoto… y las 4 zonas de Git |
| 2 | Instalar y configurar Git | 💻 | Windows, macOS y Linux · `git config` |
| 3 | Crear tu cuenta de GitHub | ☁️ | Registro, inicio de sesión y 2FA |
| 4 | **Ejercicio 1** · Tu primer repositorio | 💻 local | `init` · `status` · `add` · `commit` · `log` · `diff` |
| 5 | **Ejercicio 2** · Ramas y conflictos | 💻 local | `switch` · `merge` · resolver un conflicto |
| 6 | **Ejercicio 3** · Colaborar en GitHub | ☁️ GitHub | fork · `clone` · `push` · Pull Request |
| 7 | **Ejercicio 4** · Mantenerse al día | ☁️ GitHub | `pull` · `upstream` · `.gitignore` |
| 8 | **Ejercicio 5** · GitHub Desktop y VS Code | 🖱️ visual | Lo mismo que ya sabes, con botones |
| 9 | Comandos de profesional | 🧰 | `restore` · `revert` · `stash` · `reflog` · `blame`… |

## 🚀 El ejercicio principal: añade tu ficha

```mermaid
flowchart LR
    A["🏢 Este repo<br/>(URBOTS)"] -- "1 · Fork" --> B["🍴 Tu fork<br/>(tu copia en GitHub)"]
    B -- "2 · git clone" --> C["💻 Tu ordenador"]
    C -- "3 · rama + commit" --> C
    C -- "4 · git push" --> B
    B -- "5 · Pull Request" --> A
```

1. Pulsa **Fork** (arriba a la derecha) para crear tu copia.
2. Clona **tu fork** en tu ordenador:
   ```bash
   git clone https://github.com/<tu-usuario>/prueba-github.git
   cd prueba-github
   ```
3. Crea tu rama y tu ficha a partir de la plantilla:
   ```bash
   git switch -c participantes/<tu-usuario>
   cp participantes/_plantilla.md participantes/<tu-usuario>.md
   ```
4. Rellena tu ficha, guárdala y súbela:
   ```bash
   git add participantes/<tu-usuario>.md
   git commit -m "Añade la ficha de <tu-usuario>"
   git push -u origin participantes/<tu-usuario>
   ```
5. En GitHub pulsa **Compare & pull request** → **Create pull request**. ¡Y listo! Lo revisaremos y lo fusionaremos en directo.

> [!IMPORTANT]
> Cada persona edita **solo su propio archivo** (`participantes/<tu-usuario>.md`). Así nadie pisa el trabajo de nadie.

## 🌿 Tu propia rama

Cada participante trabaja en **su propia rama**, con este formato de nombre:

```text
participantes/<tu-usuario>
```

- 🍴 **En el taller** la creas en **tu fork** (paso 3 de arriba) y desde ahí abres el Pull Request.
- 🏢 **Si eres miembro de URBOTS** con permiso de escritura, puedes subirla directamente a este repo: `git push -u origin participantes/<tu-usuario>`.
- 👀 La rama [`participantes/ejemplo`](../../tree/participantes/ejemplo) muestra cómo queda.
- 🛡️ `main` está protegida: no admite pushes directos, force push ni borrado. **Todo entra por Pull Request.**

## 🌳 Ramas de este repositorio

| Rama | Para qué sirve |
|---|---|
| [`main`](../../tree/main) | La versión oficial. Protegida: solo se cambia mediante Pull Request |
| [`ficha-ejemplo`](../../tree/ficha-ejemplo) | Ejemplo del Ejercicio 3 (terminal) · Pull Request [#1](../../pull/1) |
| [`ficha-ejemplo-desktop`](../../tree/ficha-ejemplo-desktop) | Ejemplo del Ejercicio 5 hecho con GitHub Desktop |
| [`participantes/ejemplo`](../../tree/participantes/ejemplo) | Modelo de «tu propia rama» |

## 📁 Qué hay en el repo

```text
prueba-github/
├── 📄 README.md                  ← estás aquí
├── 📂 presentacion/
│   ├── Taller_Git_GitHub_URBOTS.pdf
│   └── Taller_Git_GitHub_URBOTS.pptx
└── 📂 participantes/
    ├── README.md
    ├── _plantilla.md             ← cópiala para tu ficha
    └── <tu-usuario>.md           ← ¡tu ficha!
```

## 📋 Chuleta rápida

| Quiero… | Terminal | GitHub Desktop |
|---|---|---|
| Ver qué ha cambiado | `git status` · `git diff` | Pestaña *Changes* |
| Preparar archivos | `git add <archivo>` | Casilla del archivo |
| Guardar una versión | `git commit -m "mensaje"` | *Commit to …* |
| Crear y cambiar de rama | `git switch -c <rama>` | *Current branch → New branch* |
| Subir a GitHub | `git push` | *Push origin* |
| Bajar cambios | `git pull` | *Fetch → Pull origin* |
| Ver el historial | `git log --oneline --graph --all` | Pestaña *History* |
| Deshacer un commit ya subido | `git revert <hash>` | Clic derecho → *Revert* |
| Guardar cambios a medias | `git stash` · `git stash pop` | *Stash all changes* |

**Rutina diaria:** `git pull` → editar → `git add` → `git commit` → `git push` 🔁

<details>
<summary>🆘 <b>Errores típicos (y cómo salir de ellos)</b></summary>

| Mensaje | Qué pasa | Solución |
|---|---|---|
| `fatal: not a git repository` | No estás en la carpeta del repo | `cd` a la carpeta correcta |
| `Please tell me who you are` | Falta tu nombre y correo | `git config --global user.name "…"` y `user.email` |
| `! [rejected] … (fetch first)` | GitHub tiene cambios que tú no | `git pull` y después `git push` |
| `403 / Permission denied` | Subes a un repo que no es tuyo | Haz push a **tu fork** · revisa `git remote -v` |
| `CONFLICT (content)` | Dos cambios en la misma línea | Edita, borra las marcas, `git add` + `git commit` |
| Pantalla rara con `~` o `:` | Estás en el paginador o en Vim | `q` · en Vim: `Esc`, `:q!` y `Enter` |

</details>

## 📚 Para seguir practicando

- 📖 [Pro Git en español](https://git-scm.com/book/es/v2), el libro oficial y gratuito
- 🎮 [Learn Git Branching](https://learngitbranching.js.org/?locale=es_ES), para dominar las ramas jugando
- 🎓 [GitHub Skills](https://skills.github.com/), cursos prácticos dentro de GitHub
- 🎁 [GitHub Education](https://education.github.com/), pack gratis con tu correo de la URV

---

<div align="center">

Hecho con 💜 para **URBOTS · Asociación de Robótica · URV**

<sub>Made by <b>John Jairo Gutierrez Posada</b> · <a href="https://github.com/juniorgp-glitch">@juniorgp-glitch</a></sub>

</div>
