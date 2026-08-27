---
name: livewire-ui
description: Complete guide, procedures, standards, and exhaustive reference for creating and maintaining Anonymous Livewire Blade UI elements and components in Laravel. Use when building, modifying, or composing dark-zinc UI elements, forms, modals, buttons, toasts, and reactive components.
---

# Livewire UI Components Comprehensive Guide & Reference

This skill is the authoritative specification for all **Anonymous Livewire Blade UI Components** residing in `resources/views/livewire/elements/` (and usable via `<x-elements.<name>>`).

---

## 1. Architectural Principles

1. **Anonymous Blade Components Only**:
   - Every element is a single `.blade.php` file in `resources/views/livewire/elements/`.
   - **No PHP class files** inside `app/Livewire/` for UI elements.
   - **No PHP 8 Attributes** (`#[Validate]`, `#[Computed]`, `#[On]`, `#[Url]`).
2. **String Quotations Standard**:
   - Double quotes (`"..."`) MUST be used for all string literals across PHP and Blade templates.
   - Single quotes (`'...'`) are allowed ONLY when required for nested syntax constraints (e.g. `class="{{ route('name') }}"`).
3. **Variable Naming Conventions**:
   - All internal PHP variables in Blade templates MUST use `snake_case` (e.g. `$base_classes`, `$size_classes`, `$error_message`, `$has_error`, `$wire_target`, `$is_checked`).
4. **Codebase Language**:
   - Code, variable names, comments, and logic MUST be in **English ONLY**.
   - User-facing labels, hints, and error strings can be **Bahasa Indonesia**.
5. **Reactivity & Directives**:
   - Declare inputs and parameters with `@props([...])`.
   - Forward HTML attributes and merge classes with `$attributes->merge([...])`.
   - Seamlessly bind reactive data with `wire:model`, `wire:model.blur`, `wire:model.live`.
   - Native Livewire target detection via `$attributes->wire("target")->value() ?? $attributes->wire("click")->value()`.

---

## 2. Design System Tokens & Styling Rules

All UI elements strictly comply with the **Dark-Only Zinc Theme**:

| Token Category | Value / Class | Description / Context |
| :--- | :--- | :--- |
| **Theme Mode** | Dark Only | No light theme classes (`bg-white`, `text-zinc-900`, `border-zinc-200` are forbidden). |
| **Page / Body Background** | `bg-zinc-900` | Global application canvas background. |
| **Card / Modal Background** | `bg-zinc-900` | Elevated container surfaces. |
| **Element Background** | `bg-zinc-800` | Inputs, select dropdowns, textareas, checkboxes, and buttons. |
| **Disabled Background** | `disabled:bg-zinc-900/60` | Darkened background for non-interactive disabled inputs. |
| **Border Color (Global)** | **`border-zinc-600`** | Standard border color level 600 across all components, dividers, and outlines. |
| **Disabled Border** | `disabled:border-zinc-600` | Border color for disabled inputs. |
| **Corner Radius (Inputs)** | **`rounded-md`** | Strictly `rounded-md` for `input`, `select`, `textarea`, `checkbox`, and prefix/suffix. |
| **Corner Radius (Buttons)** | **`rounded-md`** | Strictly `rounded-md` for `<x-elements.button>` and button-styled `<x-elements.link>`. |
| **Corner Radius (Cards/Modals)** | `rounded-2xl` | Large dialogs, modals, and toast cards. |
| **Text Primary** | `text-zinc-100` | Main input text, active button text, modal titles. |
| **Text Secondary / Muted** | `text-zinc-200` / `text-zinc-400` | Labels (`text-zinc-200`), hints/descriptions (`text-zinc-400`). |
| **Text Placeholder** | `placeholder-zinc-500` | Input and textarea placeholder text. |
| **Error State Background** | **`bg-transparent`** | **Must be transparent** (inherits container background; never filled red). |
| **Error State Border** | `border-red-500/80` | Red outline indicator for failed validation. |
| **Error State Ring** | `focus:ring-red-500/30 focus:border-red-400` | Red focus glow on error fields. |
| **Error Text / Icon** | `text-xs text-red-400` | Validation error message with `ri-error-warning-line`. |
| **Focus Rings** | `focus:ring-3 focus:outline-none` | Default `focus:border-indigo-500 focus:ring-indigo-500/30`. |

---

## 3. Exhaustive Component Catalog (10 Elements)

### 1. Button (`<x-elements.button>`)
**File**: `resources/views/livewire/elements/button.blade.php`

#### Props
- `type` (string, default: `"button"`, values: `"button"|"submit"|"reset"`)
- `variant` (string, default: `"primary"`, values: `"primary"|"secondary"|"outline"|"ghost"|"danger"|"success"|"warning"`)
- `width` (string, default: `"full"`, values: `"full"|"fit"`)
  - `"full"`: `w-full flex` (default)
  - `"fit"`: `w-fit inline-flex`
- `icon` (string|null, default: `null`, Remix Icon class, e.g. `"ri-save-line"`)
- `icon_position` (string, default: `"left"`, values: `"left"|"right"`)
- `disabled` (bool, default: `false`)

#### Loading Behavior
- Detects native Livewire target: `$wire_target = $attributes->wire("target")->value() ?? $attributes->wire("click")->value();`
- When `$wire_target` is present:
  - Adds `wire:loading.attr="disabled"` to button
  - Shows spinner `<i class="ri-loader-4-line animate-spin -ml-0.5" wire:loading wire:target="..."></i>`
  - Hides icon automatically (`wire:loading.remove wire:target="..."`)
- When `$wire_target` is NOT present (plain UI action):
  - No spinner, no loading attributes rendered.

#### Usage Examples
```blade
{{-- Livewire Submit Button (Default Full Width) --}}
<x-elements.button type="submit" variant="primary" icon="ri-save-line" wire:target="save">
    Simpan Data
</x-elements.button>

{{-- Fit Width Button --}}
<x-elements.button type="button" variant="secondary" width="fit" icon="ri-close-line" x-on:click="open = false">
    Tutup
</x-elements.button>

{{-- Livewire Action Button --}}
<x-elements.button type="button" variant="danger" icon="ri-delete-bin-line" wire:click="destroy">
    Hapus
</x-elements.button>
{{-- UI Action Button (Alpine / JS / Modal trigger) --}}
<x-elements.button type="button" variant="secondary" icon="ri-close-line" x-on:click="open = false">
    Tutup
</x-elements.button>
```

---

### 2. Input (`<x-elements.input>`)
**File**: `resources/views/livewire/elements/input.blade.php`

#### Props
- `label` (string, default: `""`)
- `name` (string, default: `""`)
- `type` (string, default: `"text"`)
- `value` (string, default: `""`)
- `placeholder` (string, default: `""`)
- `error` (string, default: `""`)
- `icon` (string|null, default: `null`)
- `icon_position` (string, default: `"left"`, values: `"left"|"right"`)
- `hint` (string, default: `""`)
- `required` (bool, default: `false`)
- `disabled` (bool, default: `false`)
- `readonly` (bool, default: `false`)
- `prefix` (string|null, default: `null`, left badge text)
- `suffix` (string|null, default: `null`, right badge text)
- `size` (string, default: `"md"`, values: `"sm"|"md"|"lg"`)

#### Features
- **Corner Radius**: `rounded-md` (prefix: `rounded-l-md`, suffix: `rounded-r-md`).
- **Error Background**: `bg-transparent`.
- **Automatic Persistence & Validation**: Falls back to `old($name, $value)` and `$errors->first($name)`.
- **Password Toggle**: When `type="password"`, automatically renders Alpine password visibility toggle (`ri-eye-line` / `ri-eye-off-line`).

#### Usage Examples
```blade
{{-- Standard Text Input --}}
<x-elements.input 
    name="username" 
    label="Username" 
    placeholder="Masukkan username..." 
    required 
    wire:model.blur="username" 
/>

{{-- Password with Automatic Eye Toggle --}}
<x-elements.input 
    name="password" 
    type="password" 
    label="Kata Sandi" 
    placeholder="••••••••" 
    icon="ri-lock-line" 
    required 
    wire:model.blur="password" 
/>

{{-- Input with Prefix / Suffix --}}
<x-elements.input 
    name="amount" 
    type="number" 
    label="Nominal Donasi" 
    prefix="Rp" 
    suffix=".00" 
    placeholder="0" 
    wire:model="amount" 
/>
```

---

### 3. Checkbox (`<x-elements.checkbox>`)
**File**: `resources/views/livewire/elements/checkbox.blade.php`

#### Props
- `label` (string, default: `""`)
- `name` (string, default: `""`)
- `value` (string, default: `"1"`)
- `checked` (bool, default: `false`)
- `error` (string, default: `""`)
- `description` (string, default: `""`)
- `disabled` (bool, default: `false`)

#### Features
- `w-4 h-4 rounded-md border-zinc-600 bg-zinc-800 text-indigo-600`.
- Label (`text-sm font-medium text-zinc-200`) and Description (`text-xs text-zinc-400`).
- Auto `old($name, $checked)` and `$errors->first($name)`.

#### Usage Examples
```blade
<x-elements.checkbox 
    name="remember" 
    label="Ingat Perangkat Ini" 
    description="Simpan sesi login selama 30 hari ke depan" 
    wire:model="remember" 
/>
```

---

### 4. Select (`<x-elements.select>`)
**File**: `resources/views/livewire/elements/select.blade.php`

#### Props
- `label` (string, default: `""`)
- `name` (string, default: `""`)
- `value` (string, default: `""`)
- `options` (array, default: `[]`, associative array `[key => label]`)
- `placeholder` (string, default: `""`)
- `error` (string, default: `""`)
- `icon` (string|null, default: `null`)
- `hint` (string, default: `""`)
- `required` (bool, default: `false`)
- `disabled` (bool, default: `false`)
- `size` (string, default: `"md"`, values: `"sm"|"md"|"lg"`)

#### Features
- `rounded-md`, `border-zinc-600`, `bg-zinc-800` (error: `bg-transparent`).
- Right chevron dropdown indicator (`ri-arrow-down-s-line`).
- Dark options background (`class="bg-zinc-800 text-zinc-100"`).
- Supports both `:options="$array"` and raw `<option>` / `<optgroup>` via slot.

#### Usage Examples
```blade
{{-- Using :options array --}}
<x-elements.select 
    name="category_id" 
    label="Kategori Proyek" 
    placeholder="-- Pilih Kategori --" 
    :options="['1' => 'Web App', '2' => 'Mobile App', '3' => 'UI/UX Design']" 
    wire:model="category_id" 
/>

{{-- Using Slot --}}
<x-elements.select name="status" label="Status Publikasi" wire:model="status">
    <option value="draft" class="bg-zinc-800 text-zinc-100">Draft</option>
    <option value="published" class="bg-zinc-800 text-zinc-100">Publikasikan</option>
    <option value="archived" class="bg-zinc-800 text-zinc-100">Arsip</option>
</x-elements.select>
```

---

### 5. Textarea (`<x-elements.textarea>`)
**File**: `resources/views/livewire/elements/textarea.blade.php`

#### Props
- `label` (string, default: `""`)
- `name` (string, default: `""`)
- `value` (string, default: `""`)
- `placeholder` (string, default: `""`)
- `error` (string, default: `""`)
- `rows` (int, default: `3`)
- `hint` (string, default: `""`)
- `required` (bool, default: `false`)
- `disabled` (bool, default: `false`)
- `readonly` (bool, default: `false`)
- `resize` (string, default: `"vertical"`, values: `"none"|"horizontal"|"both"|"vertical"`)

#### Features
- `rounded-md`, `border-zinc-600`, `bg-zinc-800` (error: `bg-transparent`).
- Auto `old($name, $value)` and `$errors->first($name)`.

#### Usage Examples
```blade
<x-elements.textarea 
    name="description" 
    label="Deskripsi Proyek" 
    rows="5" 
    placeholder="Tuliskan detail deskripsi proyek di sini..." 
    hint="Maksimal 1000 karakter" 
    wire:model.blur="description" 
/>
```

---

### 6. Link (`<x-elements.link>`)
**File**: `resources/views/livewire/elements/link.blade.php`

#### Props
- `href` (string, default: `"#"` )
- `type` (string, default: `"link"`, values: `"link"|"button"`)
- `variant` (string, default: `"primary"`, values: `"primary"|"secondary"|"outline"|"ghost"|"danger"|"success"`)
- `width` (string, default: `"full"`, values: `"full"|"fit"`, active when `type="button"`)
- `icon` (string|null, default: `null`)
- `icon_position` (string, default: `"left"`, values: `"left"|"right"`)
- `navigate` (bool, default: `false`, enables `wire:navigate`)
- `external` (bool, default: `false`, renders `target="_blank" rel="noopener noreferrer"`)

#### Features
- When `type="button"`: Uses `rounded-md`, `border-zinc-600`, default `width="full"` (`w-full flex`), can be set to `width="fit"` (`w-fit inline-flex`).
- When `type="link"`: Always `w-fit inline-flex` text link with smooth hover color and underline transition. No `size` prop.

#### Usage Examples
```blade
{{-- Text Link (Always Fit Width) --}}
<x-elements.link href="{{ route('login') }}" icon="ri-arrow-left-line">
    Kembali ke Halaman Login
</x-elements.link>

{{-- Button Link (Default Full Width) --}}
<x-elements.link href="{{ route('register') }}" type="button" variant="secondary">
    Daftar Akun Baru
</x-elements.link>

{{-- Button Link (Fit Width) with wire:navigate --}}
<x-elements.link href="{{ route('admin.projects.create') }}" type="button" variant="primary" width="fit" icon="ri-add-line" navigate>
    Tambah Proyek Baru
</x-elements.link>
```

---

### 7. Modal (`<x-elements.modal>`)
**File**: `resources/views/livewire/elements/modal.blade.php`

#### Props
- `name` (string, default: `""`, unique modal identifier)
- `title` (string, default: `""`)
- `icon` (string|null, default: `null`)
- `max_width` (string, default: `"lg"`, values: `"sm"|"md"|"lg"|"xl"|"2xl"|"3xl"|"4xl"|"5xl"|"full"`)
- `closeable` (bool, default: `true`)
- `show_close_button` (bool, default: `true`)

#### Slots
- **Default Slot**: Modal body content.
- `<x-slot:header>`: Custom header template.
- `<x-slot:footer>`: Modal actions footer.

#### Event Handling & Triggering
Modal listens to `x-on:modal.window`:
- **From Livewire Component**:
  ```php
  $this->dispatch("modal", name: "delete-modal", action: "open");
  $this->dispatch("modal", name: "delete-modal", action: "close");
  ```
- **From Alpine / Blade Button**:
  ```blade
  <x-elements.button x-on:click="$dispatch('modal', { name: 'delete-modal', action: 'open' })">
      Hapus
  </x-elements.button>
  ```

#### Usage Examples
```blade
<x-elements.modal name="delete-confirm" title="Konfirmasi Hapus" icon="ri-delete-bin-line" max_width="md">
    <p class="text-zinc-300 text-sm">Apakah Anda yakin ingin menghapus data ini? Tindakan ini permanen.</p>

    <x-slot:footer>
        <x-elements.button variant="secondary" x-on:click="$dispatch('modal', { name: 'delete-confirm', action: 'close' })">
            Batal
        </x-elements.button>
        <x-elements.button variant="danger" wire:click="destroy">
            Ya, Hapus
        </x-elements.button>
    </x-slot:footer>
</x-elements.modal>
```

---

### 8. Toast (`<x-elements.toast>`)
**File**: `resources/views/livewire/elements/toast.blade.php`

#### Props
- `position` (string, default: `"top-right"`, values: `"top-left"|"top-center"|"top-right"|"bottom-left"|"bottom-center"|"bottom-right"`)
- `duration` (int, default: `4000`, in milliseconds)

#### Features
- **Auto Session Flash Listener**:
  - `session('success')` -> Emerald toast
  - `session('error')` -> Red toast
  - `session('warning')` -> Amber toast
  - `session('info')` / `session('status')` -> Indigo toast
  - `$errors->any()` -> Generates error toasts for all validation errors.
- **Event Listener (`toast.window`)**:
  ```php
  $this->dispatch("toast", message: "Data berhasil disimpan!", type: "success", title: "BERHASIL");
  ```

#### Usage Examples
Include once in base layout (`resources/views/livewire/layouts/auth.blade.php` or `main.blade.php`):
```blade
<x-elements.toast position="top-right" duration="4000" />
```

---

### 9. Pagination (`<x-elements.pagination>`)
**File**: `resources/views/livewire/elements/pagination.blade.php`

#### Props
- `paginator` (`\Illuminate\Contracts\Pagination\LengthAwarePaginator|null`, default: `null`)
- `is_livewire` (bool, default: `true`)

#### Features
- When `is_livewire=true`: Calls `previousPage`, `gotoPage(N)`, `nextPage` on parent Livewire component with `wire:loading.attr="disabled"`.
- When `is_livewire=false`: Standard anchor pagination links.
- Results text: `Menampilkan X sampai Y dari Z hasil` (`text-sm text-zinc-400`).
- Border: `border-zinc-600`, Active page: `bg-indigo-600 border-indigo-500 text-white`.

#### Usage Examples
```blade
<x-elements.pagination :paginator="$projects" is_livewire="true" />
```

---

### 10. Image (`<x-elements.image>`)
**File**: `resources/views/livewire/elements/image.blade.php`

#### Props
- `src` (string, default: `""`)
- `alt` (string, default: `""`)
- `orientation` (string, default: `"horizontal"`, values: `"horizontal"` -> `aspect-video`, `"vertical"` -> `aspect-3/4`, `"square"` -> `aspect-square`, `"wide"` -> `aspect-21/9`)
- `aspect` (string|null, default: `null`, custom aspect ratio class)
- `fit` (string, default: `"cover"`, values: `"cover"|"contain"|"fill"|"none"`)
- `rounded` (string, default: `"rounded-xl"`)
- `loading` (string, default: `"lazy"`)
- `fallback` (string|null, default: `null`)

#### Features
- Alpine.js skeleton loader during loading (`bg-zinc-800 animate-pulse`).
- Error fallback to placeholder image.
- Border: `border-zinc-600`.

#### Usage Examples
```blade
<x-elements.image 
    src="{{ $project->image_url }}" 
    alt="{{ $project->title }}" 
    orientation="horizontal" 
    rounded="rounded-md"
/>
```

---

## 4. Scaffolding New Anonymous Elements Pattern

When creating a new element in `resources/views/livewire/elements/<new_element>.blade.php`:

```blade
@props([
    "label" => "",
    "name" => "",
    "value" => "",
    "error" => "",
    "disabled" => false,
    "size" => "md",
])

@php
    $element_id = $name ? $name : "element_" . uniqid();
    $error_message = $error ?: ($name ? $errors->first($name) : "");
    $has_error = !empty($error_message);
    $current_value = $name ? old($name, $value) : $value;

    $size_classes = match ($size) {
        "sm" => "py-1.5 text-sm rounded-md",
        "lg" => "py-3 text-base rounded-md",
        default => "py-2 text-sm rounded-md",
    };

    $border_classes = $has_error
        ? "border-red-500/80 text-red-100 placeholder-red-400/60 focus:border-red-400 focus:ring-red-500/30 bg-transparent"
        : "border-zinc-600 text-zinc-100 placeholder-zinc-500 focus:border-indigo-500 focus:ring-indigo-500/30 bg-zinc-800";
@endphp

<div class="w-full flex flex-col gap-1.5">
    @if ($label)
        <label for="{{ $element_id }}" class="text-sm font-medium text-zinc-200 select-none">
            {{ $label }}
        </label>
    @endif

    <input
        id="{{ $element_id }}"
        name="{{ $name }}"
        value="{{ $current_value }}"
        {{ $disabled ? "disabled" : "" }}
        {{ $attributes->merge([
            "class" => "w-full border transition-all duration-150 focus:outline-none focus:ring-3 disabled:bg-zinc-900/60 disabled:text-zinc-500 disabled:border-zinc-600 disabled:cursor-not-allowed " . $size_classes . " " . $border_classes
        ]) }}
    />

    @if ($has_error)
        <p class="text-xs text-red-400 flex items-center gap-1 mt-0.5">
            <i class="ri-error-warning-line shrink-0"></i>
            <span>{{ $error_message }}</span>
        </p>
    @endif
</div>
```
