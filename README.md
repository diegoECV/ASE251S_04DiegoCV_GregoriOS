# Tarjeta de Presentación Interactiva

## Autores

- **Diego Centeno Vivas**
- **Gregori Mitchell Ormeno Sánchez**

## Curso

**PROGRAMACIÓN FRONT END**

## Descripción

Aplicación interactiva desarrollada en Angular que presenta una tarjeta de presentación digital con funcionalidades modernas incluyendo:

- ✅ Datos personales y profesionales
- ✅ Foto de perfil
- ✅ Enlaces a redes profesionales (GitHub, LinkedIn)
- ✅ Sección "Sobre mí"
- ✅ Lista de habilidades técnicas
- ✅ Modo claro y oscuro
- ✅ Interfaz responsiva

## Estructura del Proyecto

```
📁 ASE242S
├── 📁 src/
│   ├── 📁 app/
│   │   ├── app.component.ts
│   │   ├── app.component.html
│   │   ├── app.component.css
│   │   ├── app.component.spec.ts
│   │   ├── app.config.ts
│   │   └── app.routes.ts
│   ├── 📁 assets/
│   │   └── (imágenes y recursos)
│   ├── index.html
│   ├── main.ts
│   └── styles.css
├── angular.json
├── package.json
├── tsconfig.json
└── README.md
```

## Tecnologías Utilizadas

- **Angular 19+** - Framework principal
- **TypeScript** - Lenguaje de programación
- **HTML5** - Estructura
- **CSS3** - Estilos y diseño responsivo
- **Ionicons** - Librería de iconos

## Características Principales

### Modo Claro/Oscuro
- Toggle para cambiar entre temas
- Transiciones suaves
- Colores optimizados para cada modo

### Datos Dinámicos
- Información personalizable
- Habilidades técnicas con array
- Contacto e información profesional

### Diseño Responsivo
- Adaptable a todos los dispositivos
- Tarjeta centrada en modo claro
- Pantalla completa en modo oscuro

## Instalación

1. Instalar dependencias:
   ```bash
   npm install
   ```

## Desarrollo

Ejecutar servidor de desarrollo:
```bash
npm start
```

Luego abrir `http://localhost:4200/` en el navegador.

## Compilación

Compilar para producción:
```bash
npm run build
```

## Datos Personalizables

Para editar la información de la tarjeta, modificar el archivo `src/app/app.component.ts`:

```typescript
name = 'Tu Nombre';
career = 'Tu Carrera';
semester = 'Semestre';
email = 'tu@email.com';
phone = 'Tu Teléfono';
city = 'Tu Ciudad';
github = 'Tu GitHub';
linkedin = 'Tu LinkedIn';
image = 'URL de tu foto';
skills = ['Skill1', 'Skill2', 'Skill3'];
about = 'Tu descripción';
```

---

**Desarrollado por:** Diego Centeno Vivas y Gregori Mitchell Ormeno Sánchez  
**Curso:** Programación Front End  
**Última actualización:** Marzo 2026
