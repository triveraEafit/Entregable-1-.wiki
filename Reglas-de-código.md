# Reglas de programación

Estas reglas son de cumplimiento obligatorio. Si un Pull Request no las
sigue, el arquitecto lo remite a esta página antes de aprobarlo.

## Controladores

1. Nunca hagas `echo` ni imprimas HTML directamente en un controlador.
2. Un controlador nunca contiene lógica de negocio compleja — esa lógica va
   en un `Service` o en el modelo. El controlador solo recibe la petición,
   llama a la capa correspondiente y retorna una vista o redirección.
3. Los datos hacia la vista se envían en **un único arreglo asociativo**
   (`return view('x', $data)`), nunca con múltiples `with()` encadenados.
4. Los controladores dependen de **interfaces** (ej. `ProductRepositoryInterface`),
   nunca instancian `new EloquentProductRepository()` directamente — se
   inyectan por el constructor.
5. Toda validación de entrada se hace con un **Form Request**, nunca con
   `if` sueltos dentro del método del controlador.

## Modelos

6. Todo modelo debe declarar explícitamente su `$fillable`. Nunca uses
   `$guarded = []`.
7. Usa Accessors/Mutators para exponer datos derivados (ej. precio
   formateado), no accedas a atributos crudos desde la vista para
   transformarlos ahí.
8. Toda relación entre modelos se implementa con los métodos de Eloquent
   (`belongsTo`, `hasMany`, etc.), nunca con consultas SQL manuales.
9. Siempre que se recorra una relación en un listado, usa eager loading
   (`with()`, `withCount()`) para evitar el problema N+1.

## Vistas

10. Todas las vistas deben ser **Blade** (`.blade.php`), nunca `.php` plano.
11. Toda vista debe extender de un layout (`layouts.app` o `layouts.admin`),
    nunca standalone.
12. Nunca abras y cierres `<?php ?>` dentro de una vista — usa directivas
    Blade (`@if`, `@foreach`, `@php` solo si es estrictamente necesario).
13. Las vistas de administrador nunca se comparten ni se mezclan con las
    vistas de usuario final.

## Rutas

14. Toda ruta debe estar asociada a un controlador (nunca closures con
    lógica) salvo para redirecciones triviales.
15. Las rutas de `/admin/*` siempre van dentro del grupo con middleware
    `auth` y `admin`.
16. Usa `Route::resource()` cuando el CRUD sea estándar, en vez de definir
    cada ruta manualmente.

## Base de datos

17. Todo cambio de esquema se hace con una **migration** nueva, nunca
    editando una migration ya subida a `main`.
18. Toda consulta usa Eloquent o el Query Builder con bindings — nunca
    concatenar SQL crudo con datos del usuario.
