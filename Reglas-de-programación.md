# Reglas de programación

Estas reglas son de cumplimiento obligatorio (la "dictadura" del curso). Si
un Pull Request no las sigue, el arquitecto lo remite a esta página antes
de aprobarlo.

## Rutas

1. Formato **string-based** obligatorio:
```php
   Route::get('/categorias', 'App\Http\Controllers\Admin\CategoryController@index')
       ->name('admin.categories.index');
```
   No usar `Route::resource()` ni el formato de array `[Controller::class, 'method']`.
2. Toda ruta debe estar asociada a un método de controlador — nunca
   closures con lógica.
3. Las rutas de `/admin/*` siempre van dentro del grupo con middleware
   `auth` y `admin`.
4. Comentarios de rutas en inglés, como el resto del código.

## Controladores

5. Nunca hagas `echo`, `dd()` ni `die()` en un controlador.
6. Un controlador nunca contiene lógica de negocio compleja — esa lógica
   va en un Repositorio o en el modelo.
7. **Cero Route Model Binding.** Los métodos que reciben un id lo hacen
   como `string $id` y buscan manualmente:
```php
   public function edit(string $id): View
   {
       $viewData = ['category' => Category::findOrFail($id)];

       return view('admin.categories.edit', $viewData);
   }
```
8. Los datos hacia la vista se envían en un único arreglo asociativo
   llamado exactamente **`$viewData`** — nunca `compact()`, nunca `with()`
   encadenado, nunca otro nombre de variable.
9. Los controladores dependen de **interfaces**
   (ej. `CategoryRepositoryInterface`), nunca instancian
   `new EloquentCategoryRepository()` directamente — se inyectan por el
   constructor.
10. Toda validación de entrada se hace con un **Form Request**, nunca con
    `if` sueltos ni `$request->validate([...])` inline.
11. Tipado obligatorio en parámetros y retorno de cada método
    (`public function show(string $id): View`).
12. Todo en inglés: nombres de variables, métodos y comentarios del código
    (el texto que ve el usuario final en las vistas sí va en español).

## Modelos

13. DocBlock inicial documentando cada atributo, incluidos `created_at` y
    `updated_at`:
```php
    /**
     * CATEGORY ATTRIBUTES
     * $this->attributes['id'] - int - primary key
     * $this->attributes['name'] - string - name of the category
     * $this->attributes['created_at'] - string - creation timestamp
     * $this->attributes['updated_at'] - string - update timestamp
     */
```
14. **Encapsulamiento estricto.** Nunca acceder a un atributo directo
    (`$model->campo`), ni desde el controlador ni desde la vista —
    siempre a través de getters/setters explícitos:
```php
    public function setName(string $name): void
    {
        $this->attributes['name'] = $name;
    }

    public function getName(): string
    {
        return $this->attributes['name'];
    }
```
    Esto incluye los timestamps (`getCreatedAt()`/`getUpdatedAt()`).
15. Orden estricto dentro de la clase: `$fillable` → Setters → Getters →
    métodos no primitivos / relaciones.
16. Todo modelo debe declarar explícitamente su `$fillable`. Nunca uses
    `$guarded = []`.
17. Si el modelo usa `HasFactory`, debe existir su Factory real. Si no se
    usa factory, no dejar el trait.
18. Toda relación entre modelos se implementa con los métodos de Eloquent
    (`belongsTo`, `hasMany`, etc.), nunca con consultas SQL manuales.
19. Siempre que se recorra una relación en un listado, usar eager loading
    (`with()`, `withCount()`) para evitar el problema N+1.

## Vistas

20. Todas las vistas deben ser **Blade** (`.blade.php`), nunca `.php`
    plano.
21. Toda vista debe extender de un layout (`layouts.app` o
    `layouts.admin`), nunca standalone.
22. Nunca abrir y cerrar `<?php ?>` dentro de una vista — usar directivas
    Blade (`@if`, `@foreach`, `@php` solo si es estrictamente necesario).
23. Nada de `<style>` inline, salvo un ejercicio muy simple sin diseño
    pedido.
24. Las vistas de administrador nunca se comparten ni se mezclan con las
    vistas de usuario final (controladores y vistas independientes).
25. Ningún acceso directo a atributos del modelo en la vista — usar los
    getters (`{{ $category->getName() }}`, no `{{ $category->name }}`).
    Si el objeto puede ser `null` (ej. formularios de creación), usar el
    operador nullsafe: `{{ $c?->getName() ?? '' }}`.
26. Todos los textos de interfaz van en `lang/{es,en}/*.php`, nunca como
    string fijo en el Blade:
```blade
    {{ __('categories.name') }}
```
## Base de datos

27. Todo cambio de esquema se hace con una **migration** nueva, nunca
    editando una migration ya subida a `main`.
28. Toda consulta usa Eloquent o el Query Builder con bindings - nunca
    concatenar SQL crudo con datos del usuario.
29. Tablas en plural, columnas en `snake_case`.
30. `$table->timestamps()` ya da `created_at`/`updated_at` - no
    declararlos aparte.

---