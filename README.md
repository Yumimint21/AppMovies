# AppMovies

Aplicación móvil híbrida desarrollada con **Ionic** y **Angular**, diseñada para explorar, buscar y gestionar información de películas consumiendo datos en tiempo real desde **The Movie Database (TMDb)**. 
Incluye navegación con Tabs, carruseles con **Swiper**, un sistema de favoritos con persistencia local y una arquitectura basada en servicios.

---

## Características principales

### Explorar películas en cartelera  
- Obtiene dinámicamente el primer y último día del mes actual.  
- Consulta la API de TMDb filtrando por fechas.  
- Vista presentada con un carrusel Swiper (antes *ion-slides*, actualizado por compatibilidad).

### Listado de películas populares  
- Ordenadas por popularidad descendente.  
- Paginación implementada con un contador interno.  
- Carga automática mediante **ion-infinite-scroll**.

### Búsqueda de películas  
- Barra de búsqueda con consultas al endpoint `/search/movie`.  
- Manejo eficiente mediante `debounce` (RxJS).  
- Resultados mostrados en componentes Swiper reutilizables.

### Detalle de película y reparto  
- Se abre en un **Modal** sin salir de la vista actual.  
- Dos llamadas API: información general y créditos.  
- Incluye botón para agregar o remover de favoritos.

### Sistema de favoritos (persistencia local)  
- Uso de **Ionic Storage** para guardar películas en el dispositivo.  
- Información disponible incluso sin conexión.  
- Integrado con la vista principal de favoritos (Tab3).

---

## Arquitectura del proyecto

La app está organizada en:

- **Páginas (Pages)**:  
  - `Tab1`: Cartelera  
  - `Tab2`: Búsqueda  
  - `Tab3`: Favoritos  

- **Componentes reutilizables** con Swiper:  
  - `SwiperBackdropComponent`  
  - `SwiperParesComponent`  
  - `SwiperPosterComponent`  
  - `MoviePosterComponent`  
  - `DetalleComponent` (Modal)

- **Servicios especializados**:  
  - `MoviesService`: comunicación con TMDb  
  - `DataLocalService`: persistencia de favoritos

- **Configuración global** mediante `environment.ts`:  
  - API Key  
  - Base URLs  
  - Ruta base para imágenes

---

## Tecnologías y Dependencias

| Categoría | Herramienta | Propósito |
|----------|-------------|----------|
| Framework | **Ionic 6** | UI móvil híbrida |
| Framework JS | **Angular 15** | Estructura, componentes y lógica reactiva |
| Integración nativa | **Capacitor 7** | Empaquetado para Android/iOS |
| Carruseles | **Swiper.js** | Reemplazo de ion-slides |
| API externa | **TMDb API** | Datos de películas |
| Persistencia | **@ionic/storage-angular** | Favoritos guardados localmente |
| Reactividad | **RxJS** | Manejo de observables |
| HTTP | **HttpClient Angular** | Peticiones REST |
| Lenguaje | **TypeScript** | Tipado estático |

---

## Requisitos previos

Asegúrate de tener instalado:

- Node.js (versión recomendada 18+)
- NPM o PNPM
- Ionic CLI  
  ```bash
  npm install -g @ionic/cli
