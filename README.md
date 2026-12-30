# Proyecto de práctica de Git

Este repositorio es un espacio para aprender y practicar los comandos y flujos de trabajo básicos de Git.

## Objetivos

- Crear y guardar cambios con commits claros.
- Trabajar con ramas y fusionar cambios.
- Practicar el uso de `git status`, `git log` y `git diff`.
- Familiarizarse con repositorios remotos y resolución de conflictos.

## Flujo básico

```bash
git status
git add .
git commit -m "Describe el cambio"
git log --oneline
```

Para practicar en una rama:

```bash
git switch -c nombre-de-la-rama
# Realiza y guarda tus cambios
git switch main
git merge nombre-de-la-rama
```

## Notas

- Usa mensajes de commit breves y descriptivos.
- Experimenta en ramas para practicar sin afectar la rama principal.
- No subas contraseñas, tokens ni otros datos sensibles. Los archivos `.env` están excluidos mediante `.gitignore`.
