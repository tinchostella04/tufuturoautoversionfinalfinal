# 📦 Subir a GitHub y Deploy a Vercel

## Paso 1: Inicializar Git

```bash
git init
git add .
git commit -m "Initial commit: Tu Futuro Auto"
```

## Paso 2: Crear Repositorio en GitHub

1. Ir a [github.com/new](https://github.com/new)
2. Nombre: `tu-futuro-auto` (o el que prefieras)
3. Descripción: `Plataforma para vender vehículos`
4. Público o Privado (tu elección)
5. **NO** agregar README, .gitignore o licencia (ya los tenemos)
6. Click "Create repository"

## Paso 3: Conectar y Push

Copiar y pegar estos comandos (reemplazá `tu-usuario`):

```bash
git remote add origin https://github.com/tu-usuario/tu-futuro-auto.git
git branch -M main
git push -u origin main
```

## Paso 4: Deploy Automático en Vercel

### Opción A: Integración GitHub → Vercel (Recomendado)

1. Ir a [vercel.com](https://vercel.com)
2. Click "Add New..." → "Project"
3. Click "Import Git Repository"
4. Seleccionar tu repo `tu-futuro-auto`
5. Agregar variables de entorno:
   ```
   VITE_SUPABASE_URL=https://tu-proyecto.supabase.co
   VITE_SUPABASE_ANON_KEY=tu-anon-key
   ```
6. Click "Deploy"

**Ventaja**: Cada `git push` hace deploy automático ✨

### Opción B: Vercel CLI

```bash
npm i -g vercel
vercel --prod
```

## Actualizaciones Futuras

Con la integración GitHub → Vercel:

```bash
# Hacer cambios en el código
git add .
git commit -m "Descripción de cambios"
git push

# Vercel hace deploy automático! 🚀
```

## URLs Finales

- **GitHub**: `https://github.com/tu-usuario/tu-futuro-auto`
- **Vercel**: `https://tu-proyecto.vercel.app`
- **Admin**: `https://tu-proyecto.vercel.app/admin`

¡Listo! 🎉
