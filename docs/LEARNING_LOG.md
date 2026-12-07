# Diario de aprendizaje
## 2026-12-07 — F00-01
- Fecha / tarea: 2026-12-07 / F00-01 Inspeccionar e inicializar repositorio.
- Concepto y objetivo: un monorepo es una raíz Git para Python y Swift. Cada IDE abre su carpeta, pero el historial es uno solo.
- Qué hice y por qué: `git init` en la raíz, commit del andamiaje y push a `origin/main`. No reescribí el README: ya existía.
- Comandos y explicación: `git init`, `git add -A`, `git commit`, `git branch -M main`, `git remote add origin`, `git push -u origin main`.
- Qué observé realmente: Xcode había creado otro repositorio en `ios/FishGuide` (`7a8e7f2`, sin remoto). El primer `git add` lo registró como gitlink (modo 160000): GitHub no habría recibido el código Swift. Tras apartar ese `.git`, el commit `75fb292` incluye los fuentes. Push observado: `main -> main` en `https://github.com/julioPicazo06/FishGuide.git`.
- Errores y solución: el gitlink se quitó del índice y el `.git` anidado se movió a `/tmp/fishguide-ios-nested-git-backup`.
- Qué aprendí / ejercicio: `git check-ignore -v` muestra qué regla del `.gitignore` excluye una ruta. Ejercicio: localiza la regla que deja fuera `ml/.venv`.
- Dudas pendientes: ninguna para esta tarea. F00-02 no está autorizada.
## Plantilla por sesión
- Fecha / tarea:
- Concepto y objetivo:
- Qué hice y por qué:
- Comandos y explicación:
- Qué observé realmente:
- Errores y solución:
- Qué aprendí / ejercicio:
- Dudas pendientes:
