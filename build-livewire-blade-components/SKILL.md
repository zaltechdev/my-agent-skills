---
name: livewire-blade-components
description: Guide, procedures, and usage documentation for Anonymous Livewire Blade UI components (pure .blade.php without PHP class files and without PHP attributes). Use when creating or modifying anonymous reactive Blade UI components for Livewire.
---

# Anonymous Livewire Blade UI Components Guide

This skill provides guidelines and patterns for **Anonymous Livewire Blade Components** — pure `.blade.php` files without dedicated PHP class files and without PHP 8 attributes.

---

## Core Rules

1. **Anonymous Only**: Components exist purely as `.blade.php` files in `resources/views/livewire/` or `resources/views/components/`.
2. **No PHP Class Files**: Do not generate or use `App\Livewire\Class.php` files.
3. **No PHP 8 Attributes**: Do not use `#[Validate]`, `#[Computed]`, `#[On]`, or `#[Url]`.
4. **Snake Case PHP Variables**: All PHP variables inside Blade templates MUST use `snake_case` (e.g. `$submit_action`, `$confirm_text`).
5. **Blade Directives & Props**: Declare props with `@props([...])` and handle attributes with `$attributes->merge([...])`.
6. **Livewire Reactivity**: Use `wire:model`, `wire:click`, `wire:submit`, `wire:loading`, and `$wire` directly inside Blade files.

---

## Component Pattern Example

### Anonymous Form Component (`resources/views/livewire/project-form.blade.php`)

```blade
@props([
    "title" => "Tambah Proyek",
    "submit_action" => "save",
])

<div class="p-6 bg-white rounded-xl border border-zinc-200 shadow-xs flex flex-col gap-4">
    @if($title)
        <h3 class="text-lg font-bold text-zinc-900">{{ $title }}</h3>
    @endif

    <form wire:submit="{{ $submit_action }}" class="flex flex-col gap-4">
        {{-- Name Input --}}
        <div class="flex flex-col gap-1">
            <x-input 
                name="name" 
                label="Nama Proyek" 
                wire:model.blur="name" 
                placeholder="Masukkan nama proyek..." 
            />
        </div>

        {{-- Price Input --}}
        <div class="flex flex-col gap-1">
            <x-input 
                name="price" 
                label="Harga Proyek" 
                type="number" 
                wire:model.live.debounce.300ms="price" 
                placeholder="0" 
            />
        </div>

        {{-- Description Textarea --}}
        <div class="flex flex-col gap-1">
            <x-textarea 
                name="description" 
                label="Deskripsi" 
                wire:model.blur="description" 
                rows="4" 
            />
        </div>

        {{-- Actions --}}
        <div class="flex items-center justify-end gap-2 pt-2">
            <x-button type="submit" variant="primary" icon="ri-save-line" wire:loading.attr="disabled">
                <span wire:loading.remove wire:target="{{ $submit_action }}">Simpan</span>
                <span wire:loading wire:target="{{ $submit_action }}">Menyimpan...</span>
            </x-button>
        </div>
    </form>
</div>
```

---

## Interactive Script & $wire Helper Pattern

For component-level client logic without PHP class files, use `@script`:

```blade
@props([
    "confirm_text" => "Apakah anda yakin?",
])

<div>
    <x-button 
        type="button" 
        variant="danger" 
        icon="ri-delete-bin-line"
        x-on:click="confirmDelete"
    >
        Hapus
    </x-button>
</div>

@script
<script>
    $wire.on("trigger-delete", () => {
        if (confirm("{{ $confirm_text }}")) {
            $wire.call("deleteItem");
        }
    });
</script>
@endscript
```

---

## Best Practices Checklist

1. **Keep Views Pure**: Structure layout and reactivity using `@props`, `$attributes`, `wire:model`, and `wire:click`.
2. **Use `snake_case`**: Always use `snake_case` for all PHP variables in Blade templates.
3. **No Class Files**: Avoid creating `app/Livewire/` PHP classes.
4. **No Attributes**: Never use PHP 8 `#[...]` attributes.
5. **Reusability**: Wrap reusable UI inputs (`<x-input>`, `<x-button>`, `<x-select>`) inside anonymous Livewire components seamlessly.
