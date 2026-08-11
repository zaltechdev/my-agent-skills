---
name: vanilla-blade-components
description: Guide, procedures, and usage documentation for all Vanilla Blade UI components in resources/views/components (no Livewire, no Inertia). Use when creating, modifying, or referencing Blade UI elements in the codebase.
---

# Vanilla Blade UI Components Guide

This project relies on **Vanilla Laravel Blade** combined with **Tailwind CSS** and **jQuery / Native JS** for interactive UI elements. **No Livewire or Inertia** is used.

All UI components reside in `resources/views/components/`.

---

## Design & Naming Principles

1. **Vanilla Blade First**: Components use pure Laravel Blade directives (`@props`, `@php`, `@once`, `@if`, `@foreach`, `$attributes->merge()`).
2. **Snake Case Variables**: All PHP variables in Blade components MUST use `snake_case` (e.g., `$border_class`, `$error_message`, `$is_checked`, `$toast_items`, `$input_value`).
3. **Automatic Form & Error Binding**: Input components (`input`, `select`, `textarea`, `checkbox`) automatically check `old($name)` for persistence and `$errors->first($name)` for error messaging.
4. **Tailwind CSS Styling**: Curated color palettes (`indigo-600`, `zinc-800`, `emerald-600`, `red-600`), focus states, disabled/readonly states, and transition utilities.
5. **Icons**: Uses Remix Icons (`ri-*`) or embedded inline SVGs.

---

## Component Reference & Usage

### 1. Button (`<x-button>`)
**Location**: `resources/views/components/button.blade.php`  
**Props**:
- `type` (default: `"button"`): Button type attribute (`button`, `submit`, `reset`).
- `variant` (default: `"primary"`): Style variant (`"primary"`, `"secondary"`, `"outline"`, `"ghost"`, `"danger"`).
- `icon` (default: `null`): Icon class string (e.g., `"ri-add-line"`).

**Usage**:
```blade
<x-button type="submit" variant="primary" icon="ri-save-line">
    Simpan Data
</x-button>

<x-button variant="danger" icon="ri-delete-bin-line">
    Hapus
</x-button>
```

---

### 2. Checkbox (`<x-checkbox>`)
**Location**: `resources/views/components/checkbox.blade.php`  
**Props**:
- `label` (default: `""`): Label text.
- `name` (default: `""`): Form input name & ID.
- `value` (default: `""`): Input value.
- `checked` (default: `false`): Initial checked status (automatically overridden by `old($name)`).
- `error` (default: `""`): Custom error message (overridden by `$errors` if present).

**Usage**:
```blade
<x-checkbox name="remember" label="Ingat Saya" value="1" />
```

---

### 3. Image (`<x-image>`)
**Location**: `resources/views/components/image.blade.php`  
**Props**:
- `src` (required): Image source URL.
- `alt` (default: `""`): Image alt text.
- `orientation` (default: `"horizontal"`): Aspect ratio shortcut (`"horizontal"` -> 16/9, `"vertical"` -> 3/4, `"square"` -> 1/1).
- `aspect` (default: `null`): Custom Tailwind aspect ratio class.

**Usage**:
```blade
<x-image src="/storage/banner.jpg" alt="Banner" orientation="horizontal" />
```

---

### 4. Input (`<x-input>`)
**Location**: `resources/views/components/input.blade.php`  
**Props**:
- `label` (default: `""`): Input label.
- `name` (default: `""`): Input name & ID.
- `type` (default: `"text"`): Input type (`text`, `email`, `password`, `number`, etc.).
- `value` (default: `""`): Default value (automatically overridden by `old($name)`).
- `error` (default: `""`): Manual error message.
- `icon` (default: `null`): Left-side icon class (e.g., `"ri-mail-line"`).

**Usage**:
```blade
<x-input name="email" label="Alamat Email" type="email" icon="ri-mail-line" placeholder="user@example.com" />
```

---

### 5. Line (`<x-line>`)
**Location**: `resources/views/components/line.blade.php`  
Horizontal divider line.

**Usage**:
```blade
<x-line />
```

---

### 6. Link (`<x-link>`)
**Location**: `resources/views/components/link.blade.php`  
**Props**:
- `href` (default: `"#"`): Target URL.
- `type` (default: `"link"`): Display type (`"link"` for text link, `"button"` for button-styled link).
- `variant` (default: `"primary"`): Color variant (`"primary"`, `"secondary"`, `"outline"`, `"ghost"`).
- `icon` (default: `null`): Icon class.

**Usage**:
```blade
{{-- Text Link --}}
<x-link href="{{ route('admin.dashboard') }}" icon="ri-arrow-left-line">
    Kembali
</x-link>

{{-- Button-Styled Link --}}
<x-link href="{{ route('admin.project.create') }}" type="button" variant="primary" icon="ri-add-line">
    Tambah Proyek
</x-link>
```

---

### 7. Modal (`<x-modal>`)
**Location**: `resources/views/components/modal.blade.php`  
Native `<dialog>` modal with jQuery / JS helper functions.

**Props**:
- `name` (required): Unique modal identifier.
- `title` (default: `""`): Modal header title.

**Opening & Closing**:
- HTML Data Attributes: `data-open-modal="modal-name"`, `data-close-modal="modal-name"`
- JavaScript Functions: `openModal('modal-name')`, `closeModal('modal-name')`

**Usage**:
```blade
{{-- Modal Markup --}}
<x-modal name="delete-confirm" title="Konfirmasi Hapus">
    <p>Apakah Anda yakin ingin menghapus data ini?</p>
    <div class="flex justify-end gap-2 mt-4">
        <x-button variant="secondary" data-close-modal="delete-confirm">Batal</x-button>
        <x-button variant="danger">Hapus</x-button>
    </div>
</x-modal>

{{-- Trigger Button --}}
<x-button data-open-modal="delete-confirm" variant="danger" icon="ri-delete-bin-line">
    Hapus Data
</x-button>
```

---

### 8. Pagination (`<x-pagination>`)
**Location**: `resources/views/components/pagination.blade.php`  
Renders pagination links for Laravel LengthAwarePaginator instances.

**Props**:
- `paginator` (required): Laravel paginator instance (`$data`).

**Usage**:
```blade
<x-pagination :paginator="$projects" />
```

---

### 9. Select (`<x-select>`)
**Location**: `resources/views/components/select.blade.php`  
**Props**:
- `label` (default: `""`): Select label.
- `name` (default: `""`): Form select name & ID.
- `value` (default: `""`): Default selected value (automatically checks `old($name)`).
- `error` (default: `""`): Manual error message.
- `icon` (default: `null`): Left icon class.

**Usage**:
```blade
<x-select name="category_id" label="Kategori" icon="ri-folder-line">
    <option value="">Pilih Kategori</option>
    <option value="1" @selected(old('category_id', $item->category_id ?? '') == '1')>Elektronik</option>
</x-select>
```

---

### 10. Textarea (`<x-textarea>`)
**Location**: `resources/views/components/textarea.blade.php`  
**Props**:
- `label` (default: `""`): Textarea label.
- `name` (default: `""`): Textarea name & ID.
- `value` (default: `""`): Default value (automatically checks `old($name)` or slot).
- `error` (default: `""`): Manual error message.
- `rows` (default: `3`): Row count.

**Usage**:
```blade
<x-textarea name="description" label="Deskripsi" rows="5" placeholder="Tulis deskripsi..." />
```

---

### 11. Toast (`<x-toast>`)
**Location**: `resources/views/components/toast.blade.php`  
Global toast notification system. Dynamically handles flashed session messages (`_flash.old` / `_flash.new`) and general errors (`withErrors()`).

**Props**:
- `id` (default: `"global-toast"`): Container element ID.

**Initialization (Include once in base layout)**:
```blade
<x-toast />
```

**Triggering from Laravel Controller**:
- Session Flash (`with()`):
  ```php
  return redirect()->back()->with("success", "Berhasil menyimpan data!");
  return redirect()->back()->with("logged", "Anda berhasil login!");
  ```
- General Errors (`withErrors()`):
  ```php
  return redirect()->back()->withErrors("Sesi anda sudah habis!");
  return redirect()->back()->withErrors(["error" => "Gagal terhubung ke database!"]);
  ```

**Triggering from JavaScript**:
```js
showToast("Pesan sukses!", "success"); // Tipe: "success", "error", "warning", "info"
```

---

## Best Practices

1. **Do NOT install or introduce Livewire / Inertia** for UI components. Stick to Vanilla Blade.
2. **Use `snake_case` for all PHP variables** inside Blade component templates.
3. **Reuse Existing Components**: Always prefer `<x-input>`, `<x-button>`, `<x-select>`, `<x-textarea>`, `<x-checkbox>`, `<x-modal>`, `<x-toast>` over writing raw HTML elements.
4. **Double Quotes String Standard**: Use `"..."` for string literals across PHP & Blade templates per project conventions.
5. **Preserve Error Flow**: Allow form components to auto-fetch `$errors->first($name)` and `old($name)`.
