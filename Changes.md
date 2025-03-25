---

This page contains information about changes in different versions, starting from version 0.2.5.

---

# v0.2.5

## 🚨 Breaking Changes

### Container Creating

The methods `with_header`, `with_option`, and `with_text` in `Container` now take the required data as arguments to create the components, instead of accepting the components directly.

Before:
```rust
let mut container = tui::con::Container::new()
    .with_header(tui::cpn::hed::Header::new("Header"))
    .with_option(tui::cpn::opt::Option::new("Option", callback))
    .with_text(tui::cpn::txt::Text::new("Text", tui::cpn::txt::TextFlags::NONE));
```

v0.2.5:
```rust
let container = con::Container::new()
    .with_header("Header")
    .with_option("Option", callback)
    .with_text("Text", cpn::txt::TextFlags::NONE);
```

---