# React Clima con TypeScript

Aplicación realizada con React, TypeScript y Vite que permite consultar el clima actual de una ciudad utilizando la API pública de OpenWeather. El usuario selecciona el país, ingresa la ciudad y el sistema muestra temperatura actual, mínima y máxima. Cuando la ciudad no existe, se muestra una alerta amigable y mientras se consulta la API se despliega un componente de carga.

## Características principales

- Búsqueda de ciudades por país con validación de formularios controlados.
- Obtención de coordenadas y datos meteorológicos mediante la API de OpenWeather.
- Manejo de estado globalizado con un custom hook (`useWeather`) que expone estado, indicadores de carga y manejo de errores.
- Validación de las respuestas HTTP con Zod para garantizar tipado seguro.
- Componentes reutilizables para alertas, spinner y detalle del clima, con estilos modulares.

## Tecnologías utilizadas

- React 19 + TypeScript + Vite 7.
- Axios para las peticiones HTTP.
- Zod y Valibot (opcional) para validación de esquemas.
- CSS Modules para los estilos de componentes.
- ESLint + TypeScript ESLint para mantener buenas prácticas.

## Requisitos previos

- Node.js 18 o superior y npm 9+.
- Una clave de la API de [OpenWeather](https://openweathermap.org/api) para consumir los endpoints geográficos y de clima.

## Cómo clonar y ejecutar el proyecto

```bash
# 1. Clonar el repositorio
git clone https://github.com/YamilGZ/react-clima-typescript-ygz.git
cd react-clima-typescript-ygz

# 2. Instalar dependencias
npm install

# 3. Configurar variables de entorno
cp .env.example .env # si no existe, crea el archivo manualmente
```

En el archivo `.env` agrega tu clave:

```
VITE_API_KEY=tu_api_key_de_openweather
```

```bash
# 4. Levantar el servidor de desarrollo
npm run dev

# 5. Compilar para producción (opcional)
npm run build

# 6. Previsualizar el build (opcional)
npm run preview
```

## Scripts disponibles

- `npm run dev`: inicia el servidor de desarrollo con recarga en caliente.
- `npm run build`: genera la versión optimizada para producción.
- `npm run preview`: sirve localmente el build generado.
- `npm run lint`: ejecuta las reglas de ESLint sobre el proyecto.

## Estructura breve

```
src/
├── components/       # Formulario, alertas, spinner y detalle de clima
├── data/             # Catálogo de países disponibles
├── hooks/            # Hook useWeather con la lógica de negocio
├── types/            # Tipados compartidos
└── utils/            # Funciones auxiliares (conversión de temperaturas, etc.)
```

Con esto tendrás todo lo necesario para clonar, configurar y ejecutar la aplicación localmente.