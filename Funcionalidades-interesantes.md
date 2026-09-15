# Funcionalidades interesantes

El PDF exige al menos 4 funcionalidades distintas a crear/editar/borrar/leer.
Estas son las implementadas hasta ahora:

## 1. Búsqueda de productos por nombre

- **Controlador:** `app/Http/Controllers/ProductController.php`, línea 31
  (`search(Request $request): View`)
- **Repositorio:** `app/Repositories/EloquentProductRepository.php`, línea 30
  (`searchByName(string $term, int $perPage = 12)`)
- **Ruta:** `GET /productos/buscar` → `products.search`

## 2. Top 4 productos más comentados

- **Controlador:** `app/Http/Controllers/ProductController.php`, línea 76
  (`topCommented(): View`)
- **Repositorio:** `app/Repositories/EloquentProductRepository.php`, línea 81
  (`topCommented(int $limit = 4)`)
- **Ruta:** `GET /productos/mas-comentados` → `products.top-commented`

## 3. Filtro de productos por categoría y/o marca

- **Controlador:** `app/Http/Controllers/ProductController.php`, línea 48
  (`filter(Request $request): View`)
- **Repositorio:** `app/Repositories/EloquentProductRepository.php`, línea 43
  (`filterByCategoryAndBrand(?int $categoryId, ?int $brandId, int $perPage = 12)`)
- **Ruta:** `GET /productos/filtro` → `products.filter`

## 4. (Pendiente)

Falta una cuarta funcionalidad — candidatas: top productos más vendidos o factura en PDF de un pedido