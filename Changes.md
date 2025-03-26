---

This page contains information about changes in different versions, starting from version 0.2.7.

---

# v0.2.7

## Breaking Changes

### Container Creating

The methods `with_header`, `with_option`, and `with_text` in `Container` now take the required data as arguments to create the components, instead of accepting the components directly.

Before:
```rust
use feather_tui as tui;

let mut container = tui::con::Container::new()
    .with_header(tui::cpn::hed::Header::new("Header"))
    .with_option(tui::cpn::opt::Option::new("Option", callback))
    .with_text(tui::cpn::txt::Text::new("Text", tui::cpn::txt::TextFlags::NONE));
```

v0.2.7:
```rust
use feather_tui as tui;

let mut container = tui::con::Container::new()
    .with_header("Header")
    .with_option("Option", callback)
    .with_text("Text", cpn::txt::TextFlags::NONE);
```

---

# v0.2.8

## Breaking Changes

### Module Alias Rename

The `selector` module default alias have been rename to `slc` instead of `sel`.

Before
```rust
use feather_tui as tui;

let selector = sel::Selector::new(up_trig, down_trig, selc_trig);
```

v0.2.8
```rust
use feather_tui as tui;

let selector = slc::Selector::new(up_trig, down_trig, selc_trig);
```

## Enhancements

### Documentation

* Added more documentation to the `cpn::header`, `cpn::option`, `cpn::text`, and `lib` modules.
* Updated documentation for the `selector` module.

---

# v0.2.9 (Hotfix)

This version is a hotfix; refer to v0.2.8 for the changelog.

---

# v0.3.0

## Enhancements

### Derives

* `Renderer` now derives `Clone`, `Debug`, `PartialEq`, and `Eq`.
* `Header` now derives `Clone`, `Debug`, `PartialEq`, and `Eq`.
* `TextFlags` now derives `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`, and `Default`
* `Text` now derives `Debug`, `Clone` and `PartialEq`.

### Documentation

* Updated documentation for new derives.

---