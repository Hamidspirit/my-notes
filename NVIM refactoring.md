
### Root-switching and navigation shortcuts

These are the ones you're after:

|Key|Action|
|---|---|
|**`<leader>fe`**|Toggle file explorer (Neo-tree)|
|**`<leader>fE`**|Open Neo-tree in the **current working directory**|
|**`<leader>e`**|Focus Neo-tree and reveal current file|
|**`<BS>` (backspace inside Neo-tree)**|Go to **parent directory** (navigate up)|
|**`C`**|**Set root** to the folder under cursor|
|**`u`**|Move up without making it root|
|**`o`** or **`<CR>`**|Open file/directory|
|**`-`** _(sometimes mapped depending on version)_|Go to parent directory|

The magic ones for you are:

### 🔥 `C` – make the selected folder the new root

### 🔼 `<BS>` or `u` – move to parent directory


# 🛠 Neovim JSON Refactor Cheat Sheet

_A practical guide for cleaning & transforming JSON using Vim regex and commands._

---

## 📌 Overview

This document summarizes useful `:%s`, regex substitutions, macros and commands used to refactor JSON in **Neovim/LazyVim**.

You can use this file as a **reference for future data cleaning**, especially when working with JSON, TypeORM seed data or API datasets.

---

## 🔥 Global Search & Replace Syntax

|Command format|Meaning|
|---|---|
|`:%s/old/new/g`|Replace all occurrences in the file|
|`:%s/old/new/gc`|Replace with confirmation per match|
|`:s/old/new/g`|Replace only inside visual selection|
|`:%s/pattern//g`|Remove matched text|

---

## 1️⃣ Remove `(type)` annotations from keys

**Use when JSON has keys like `name(string)` → `name`**

```vim
:%s/([^)]*)//g
```

✔ Removes anything inside parentheses.  
Useful for cleaning exported DB schemas.

---

## 2️⃣ Remove spaces after key names

**Fix `name ":` → `name":`**

```vim
:%s/"\([^"]*\) "\s*:/\"\1\":/g
```

✔ Captures the key text and removes trailing whitespace.

---

## 3️⃣ Convert `null` ↔ `undefined`

### Replace **all `null` → `undefined`** in current file

```vim
:%s/\<null\>/undefined/g
```

### The opposite (if needed later):

```vim
:%s/\<undefined\>/null/g
```

### Replace only specific field (safer)

```vim
:%s/"flagUrl":\s*undefined/"flagUrl": null/g
```

✔ Aimed only at `"flagUrl"`

---

## 4️⃣ Wrap objects in an array

When file contains many `{...}` objects but no surrounding array:

```vim
ggO[
G$a]
```

|Action|Meaning|
|---|---|
|`gg`|go to top|
|`O[`|insert `[` above first line|
|`G`|go to bottom|
|`a]`|append `]` at end|

---

## 5️⃣ Convert foreign keys `"countryId": 3` → `"country": { "id": 3 }`

For TypeORM relation-style seeding:

```vim
:%s/"countryId":\s*\(\d\+\)/"country": {"id": \1}/g
```

✔ Captures the number & injects it properly.

---

## 6️⃣ Convert numeric phone codes to string `"49"` (optional)

```vim
:%s/"phoneCode": \zs\d\+/\"&\"/
```

✔ Only affects values in `phoneCode`.

---

## 7️⃣ Preview changes before applying (safe mode)

```vim
:%s/pattern/replacement/gn
```

Shows match count only.

Example:

```vim
:%s/null/undefined/gn
```

---

## 8️⃣ Format JSON automatically

### If you have jq installed:

```vim
:%!jq .
```

### Or basic indentation:

```vim
gg=G
```

---

## 🧾 Useful Visual Range Workflow

|Action|Command|
|---|---|
|Select text then replace only inside selection|`:'<,'>s/old/new/g`|
|Select block mode (column-based edits)|`Ctrl+v`|
|Multi cursor-ish repeats|`.` (repeat last action)|

---

## ⚙ Quality of Life Keybinding (optional)

Add to `~/.config/nvim/lua/plugins/keymaps.lua`:

```lua
vim.keymap.set("n", "<leader>jf", function()
  vim.cmd([[
    %s/([^)]*)//g
    %s/"\([^"]*\) "\s*:/\"\1\":/g
    %s/\<null\>/undefined/g
  ]])
end, { desc = "JSON Format & Cleanup" })
```

Press:

```
<leader>jf
```

→ auto clean JSON in one shot.

---

## 🏁 Final Notes

This document covers:

✔ JSON key cleanup  
✔ whitespace fixes  
✔ null <> undefined conversions  
✔ array wrapping  
✔ TypeORM relation mapping  
✔ Vim regex mastery  
✔ preview & safe replace tools
