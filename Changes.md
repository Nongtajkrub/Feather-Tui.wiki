---

This page contains information about changes in different versions, starting from version 0.2.7.

---

# 🟢 v0.2.7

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

# 🟢 v0.2.8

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

### Documentation Improvements

* Added more documentation to the `cpn::header`, `cpn::option`, `cpn::text`, and `lib` modules.
* Updated documentation for the `selector` module.

---

# 🟢 v0.2.9 (Hotfix)

This version is a hotfix; refer to v0.2.8 for the changelog.

---

# 🟢 v0.3.0

## Enhancements

### Derives

* `Renderer` now derives `Clone`, `Debug`, `PartialEq`, and `Eq`.
* `Header` now derives `Clone`, `Debug`, `PartialEq`, and `Eq`.
* `TextFlags` now derives `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`, and `Default`
* `Text` now derives `Debug`, `Clone` and `PartialEq`.

### Documentation Improvements

Updated documentation for new derives.

---

# 🟢 v1.0.0

## Breaking Changes

### TextFlags Flag Removal

Removed unnecessary flags from TextFlags that had no effect when unset. For example, text is always left-aligned even without the `ALIGN_LEFT` flag set. Here is a list of removed flags and the reasons for their removal:

| Flag          | Reason                    |
|---------------|---------------------------|
| ALIGN_LEFT    | Default behavior.         |
| COLOR_FORE    | Default behavior.         |

### TextFlags Flag Rename

`TextFlags::ALIGN_CENTER` has been renamed to `TextFlags::ALIGN_MIDDLE`.

Before:
```rust
use feather_tui as tui;

tui::cpn::txt::Text::new("Text", tui::cpn::txt::TextFlags::ALIGN_CENTER);
```

v1.0.0:
```rust
use feather_tui as tui;

tui::cpn::txt::Text::new("Text", tui::cpn::txt::TextFlags::ALIGN_MIDDLE);
```

### Error Handling

Several methods and functions have been updated to use `FtuiResult<T>` for more robust error handling. This allows for better error reporting and graceful error management in your applications. Here is a lists of methods, constructors, and functions that can return an error:

* `container::Container::looper`
* `container::Container::with_header`
* `container::Container::with_option`
* `container::Container::with_text`
* `container::Container::selector_mut`
* `components::opt::Header::new`
* `components::hed::Option::new`
* `components::txt::Text::new`
* `input::line`
* `input::key`
* `input::key_char`
* `callback::cast_arg`
* `trigger::cast_arg`

Before:
```rust
use feather_tui as tui;

// This could result in unexpected behavior since both COLOR_RED and COLOR_BLUE are set.
tui::cpn::txt::Text::new(
    "Text",
    tui::cpn::txt::TextFlags::COLOR_RED | tui::cpn::txt::TextFlags::COLOR_BLUE);
```

v1.0.0
```rust
use feather_tui as tui;

fn main() -> tui::err::FtuiResult<()> {
    // This ensures that errors are properly handled, making Feather-Tui more reliable.
    tui::cpn::txt::Text::new(
        "Text",
        tui::cpn::txt::TextFlags::COLOR_RED | tui::cpn::txt::TextFlags::COLOR_BLUE)?;

    // Alternatively you can also print the error.
    match tui::cpn::txt::Text::new(
        "Text",
        tui::cpn::txt::TextFlags::COLOR_RED | tui::cpn::txt::TextFlags::COLOR_BLUE)
    {
        Ok(_text) => (),
        Err(e) => {
            eprintln!("Error: {}", e);
            return Err(e);
        }
    };

    Ok(())
}
```

### Trigger And Callback Function Can Return Error

A trigger and callback functions can now also return errors (`FtuiError`), allowing for better error handling and robustness.

Before:
```rust
use feather_tui as tui;

// A trigger function returning true.
tui::trg_new_trigger_func!(trigger_func, _arg, {
    true
});

// A callback function that do nothing.
tui::cbk_new_callback_func!(callback_func, _arg, {

});
```

v1.0.0
```rust
use feather_tui as tui;

// A trigger function returning true.
tui::trg_new_trigger_func!(trigger_func, _arg, {
    Ok(true)
});

// A callback function that do nothing.
tui::cbk_new_callback_func!(callback_func, _arg, {
    Ok(())
});
```

### Trigger And Callback Function Argument Casting

Trigger and Callback now store arguments as `Option<Box<dyn Any>>`, changing the way arguments are cast to specific types. This makes casting more complex, so a new function, [`cast_arg`](https://github.com/Nongtajkrub/Feather-Tui/wiki/Changes#trigger-and-callback-function-argument-casting-1), has been introduced to simplify the process.

Before:
```rust
// Assuming the argument name is "arg"
arg.downcast_ref::<T>().unwrap()
```

v1.0.0
```rust
// Assuming the argument name is "arg"
arg.as_ref().unwrap().downcast_ref::<T>().unwrap()
```

## Enhancements

### TextFlags Now Optional

When creating a text component, you can now use `None` instead of `TextFlags::NONE` to indicate that no additional flags are needed. This is because `Text::new` now accept an `Impl Into<Option<TextFlags>>` for the flags, rather than just a plain `TextFlags`.

Before:
``` rust
use feather_tui as tui;

tui::cpn::txt::Text::new("Text", tui::cpn::txt::TextFlags::NONE);
```

v1.0.0
```rust
use feather_tui as tui;

tui::cpn::txt::Text::new("Text", None);

// This still work as well
tui::cpn::txt::Text::new("Text", tui::cpn::txt::TextFlags::NONE);
```

### Trigger And Callback Function Argument Casting

A new function, `cast_arg`, has been added to simplify casting an argument to a specific type in a trigger or callback function.

Without `cast_arg`:
```rust
// Assuming the argument name is "arg".
// If no argument is passed or the argument is not a T type, Rust will panic.
// The code is lengthy and difficult to read.
arg.as_ref().unwrap().downcast_ref::<T>().unwrap();
```

With `cast_arg`:
```rust
use feather_tui as tui;

// For casting a trigger argument.
// Assuming the argument name is "arg".
// If no argument is passed or the argument is not a T, an error is returned.
// The code is shorter and easier to read.
tui::trg::cast_arg::<T>(arg)?;

// For casting a callback argument.
tui::cbk::cast_arg::<T>(arg)?;
```

### Trigger And Callback No Argument Is Possible

Previously, creating a `Trigger` or `Callback` that took no arguments was not possible. With the introduction of the `no_arg` constructor, this limitation has been removed, allowing for triggers and callbacks that require no arguments.

Before:
```rust
use feather_tui as tui;

// Creating a Callback or Trigger with no arguments was not possible.

// Assuming trigger_func is created elsewhere.
tui::trg::Trigger::new(trigger_func, 0);

// Assuming callback_func is created elsewhere.
tui::cbk::Callback::new(callback_func, 0);
```

v1.0.0:
```rust
use feather_tui as tui;

// You can now create a Callback or Trigger that takes no argument using the no_arg constructor.

// Assuming trigger_func is created elsewhere.
tui::trg::Trigger::no_arg(trigger_func);

// Assuming callback_func is created elsewhere.
tui::cbk::Callback::no_arg(callback_func);
```

### Trigger And Callback Removing Argument Is Possible

You can now remove the argument from a `Trigger` or `Callback` using the `remove_arg` method.

Before:
```rust
// Not possible or not support.
```

v1.0.0
```rust
use feather_tui as tui;

// Create a Trigger with the argument of 5.
// Assuming trigger_func is created elsewhere.
let mut trigger = tui::trg::Trigger::new(trigger_func, 5u32);

// Remove argument from the trigger.
trigger.remove_arg();

// Create a Callback with the argument of 5.
// Assuming callback_func is created elsewhere.
let mut callback = tui::cbk::Callback::new(callback_func, 5u32);

// Remove argument from the callback.
callback.remove_arg();
```

### Documentation Improvements

Updated documentation for new error handling.

---

# 🟢 v1.0.1 (Hotfix)

This version is a hotfix; refer to v1.0.0 for the changelog.

---

# 🟢 v1.0.2

## Enhancements

### Container Looper Error Handling

The `Container::looper` method no longer returns the `ContainerLooperNoSelector` error when the container has no `Option` components, even if no selector is provided.

Before:
```rust
fn main() -> tui::err::FtuiResult<()> {
    let mut container = tui::con::Container::new()
        .with_header("Header")?;

    // Results in an error even though no selector is needed.
    container.looper()?;

    Ok(())
}
```

v1.0.2
```rust
fn main() -> tui::err::FtuiResult<()> {
    let mut container = tui::con::Container::new()
        .with_header("Header")?;

    // No longer results in an error as no selector is needed.
    container.looper()?;

    Ok(())
}
```

### Documentation Improvements

Fully documented the `error` module.

---

# 🟢 v1.0.3 (Hotfix)

This version is a hotfix; refer to v1.0.2 for the changelog.

---

# 🟢 v2.0.0

## Breaking Changes

### License Change

Feather-Tui has updated its license from `MIT` to the [`Apache-2.0 License`](https://www.apache.org/licenses/LICENSE-2.0).

### Fix Private Methods Not Private

Previously, methods that were intended to be private to the user were mistakenly public, causing unnecessary recommendations in user IntelliSense. These methods are now correctly marked as `pub(crate)` to limit their visibility to the crate. However, this change may result in existing code breaking. Below is a list of the affected methods:

* `components::hed::Header::len`
* `components::hed::Header::label`
* `components::opt::Option::set_line`
* `components::opt::Option::line`
* `components::opt::Option::label`
* `components::opt::Option::selc_on`
* `components::opt::Option::callback`
* `components::opt::Option::set_selc_on`
* `components::txt::Text::set_line`
* `components::txt::Text::line`
* `components::txt::Text::label`
* `components::txt::Text::len`
* `components::txt::Text::set_pos`
* `components::txt::Text::pos`
* `components::txt::Text::pos_resolve`
* `components::txt::Text::set_pos_resolve`
* `components::txt::Text::flags`
* `components::txt::Text::color`
* `container::Container::header`
* `container::Container::options`
* `container::Container::texts`
* `container::Container::texts_mut`

Before:
```rust
use feather_tui as tui;

// label is a getter method and was not meant to be called by the user.
tui::cpn::hed::Header::new("Header").label();
```

v2.0.0:
```rust
use feather_tui as tui;

// label is no longer callable by the user.
tui::cpn::hed::Header::new("Header").label();
```

### Remove A Constant

The constant `READ_KEY_FAIL_ERRMSG` has been removed, as it is no longer necessary following the implementation of error handling in version v1.0.0.

Before:
```rust
use feather_tui as tui;

// Prior to v1.0.0, the constant could be used like this.
tui::inp::key_char().expect(tui::inp::READ_KEY_FAIL_ERRMSG);
```

v2.0.0:
```rust
use feather_tui as tui;

// With v1.0.0 and beyond, error handling is now done as follows.
tui::inp::key_char()?;
```

### Remove An Error

The error `RendererContainerNoHeader` is removed [since the `Renderer::render` method no longer requires the container to have a header.](https://github.com/Nongtajkrub/Feather-Tui/wiki/Changes#renderer-no-longer-requires-a-header)

## Enhancements

### Text Components Styling

In version 2.0.0, `Text` components now support additional styling options such as bold, dim, italic, underlined, and strike through. This is made possible by new flags in the TextFlags enum: `STYLE_BOLD`, `STYLE_DIM`, `STYLE_ITALIC`, `STYLE_UNDER`, and `STYLE_STRIKE`. However it is important to note that some terminal emulator does not support every styling.

Before:
```rust
// Not possible or not supported.
```

v2.0.0
```rust
// Bold text!
tui::cpn::Text::new("Text!", tui::cpn::TextFlags::STYLE_BOLD)?;

// Dim text!
tui::cpn::Text::new("Text!", tui::cpn::TextFlags::STYLE_DIM)?;

// Italic text!
tui::cpn::Text::new("Text!", tui::cpn::TextFlags::STYLE_ITALIC)?;

// Underlined text!
tui::cpn::Text::new("Text!", tui::cpn::TextFlags::STYLE_UNDER)?;

// Strike-through text!
tui::cpn::Text::new("Text!", tui::cpn::TextFlags::STYLE_STRIKE)?;

// Everything text!
tui::cpn::Text::new(
    "Text!", 
    tui::cpn::TextFlags::STYLE_BOLD |
    tui::cpn::TextFlags::STYLE_DIM | 
    tui::cpn::TextFlags::STYLE_ITALIC |
    tui::cpn::TextFlags::STYLE_UNDER |
    tui::cpn::TextFlags::STYLE_STRIKE)?;
```
 
### Renderer No Longer Requires a Header

The `Renderer::render` method no longer requires the container to have a header.

Before:
```rust
use feather_tui as tui;

// Create a container with only a single text component.
let mut container = tui::con::Container::new()
    .with_text("Text", None)?;

let mut renderer = tui::ren::Renderer::new(40, 20);

// This will result in a RendererContainerNoHeader error.
renderer.render(&mut container)?;
```

v2.0.0:
```rust
use feather_tui as tui;

// Create a container with only a single text component.
let mut container = tui::con::Container::new()
    .with_text("Text", None)?;

let mut renderer = tui::ren::Renderer::new(40, 20);

// No error will occur.
renderer.render(&mut container)?;
```

### Reduce Abstraction For Component Modules

In version 2.0.0, I've streamlined the module paths for component modules by removing unnecessary steps. You can also reduce abstraction further by enabling the [`reduce_abstraction` feature](https://github.com/Nongtajkrub/Feather-Tui/wiki/Changes#reduce-abstraction-feature).

Before:
```rust
use feather_tui as tui;

tui::cpn::hed::Header::new("Header");
tui::cpn::opt::Option::new("Option", callback);
tui::cpn::txt::Text::new("Text", tui::cpn::txt::TextFlags::ALIGN_RIGHT);
```

v2.0.0
```rust
use feather_tui as tui;

tui::cpn::Header::new("Header");
tui::cpn::Option::new("Option", callback);
tui::cpn::Text::new("Text", tui::cpn::TextFlags::ALIGN_RIGHT);

// The previous module paths still work:
tui::cpn::hed::Header::new("Header");
tui::cpn::opt::Option::new("Option", callback);
tui::cpn::txt::Text::new("Text", tui::cpn::txt::TextFlags::ALIGN_RIGHT);
```

### Reduce Abstraction Feature

You can now enable the `reduce_abstraction` feature in `Feather-Tui` via your `Cargo.toml` to simplify the module structure and reduce abstraction:

```toml
feather-tui = { version = "2.0", features = ["reduce_abstraction"] }
```

When enabled, this feature flattens certain module paths to make the API more ergonomic and direct.

Without the feature:
```rust
use feather_tui as tui;

tui::ren::Renderer::new(40, 20);
tui::cpn::Header::new("Header");
```

With `reduce_abstraction`:
```rust
use feather_tui as tui;

tui::Renderer::new(40, 20);
tui::Header::new("Header");
```

### Container Too Big Error

A new error called `RendererContainerTooBig` have been added. This error occurs when attempting to call the `Renderer::render` method with a container that exceeds the dimensions of the renderer. There are two cases where a container is considered "too big":

1. A component's label is longer than the renderer's width.
2. The total number of components exceeds the renderer's height.

Before:
```rust
use feather_tui as tui;

let mut container = tui::con::Container::new()
    .with_header("Header!")?
    .with_text("Label", None)?;

let mut renderer = tui::ren::Renderer::new(1, 1);

// This would cause a panic.
renderer.render(&mut container)?;
```

v2.0.0
```rust
use feather_tui as tui;

let mut container = tui::con::Container::new()
    .with_header("Header!")?
    .with_text("Label", None)?;

let mut renderer = tui::ren::Renderer::new(1, 1);

// This will now result in the RendererContainerTooBig error.
renderer.render(&mut container)?;
```

### Fix Cursor Not Hidden

Resolved an issue where the cursor was not being hidden as expected when the `ren::ready` function was called.

### Guide Updated and Improved

The guide has been updated and enhanced with a new [text styling section](https://github.com/Nongtajkrub/Feather-Tui/wiki/Guide#-textflags).

---

# 🟢 v3.0.0

## Breaking Changes

### More Function Can Now Return Error

In version 3.0.0, a [bug fix](https://github.com/Nongtajkrub/Feather-Tui/wiki/Changes#fix-stdout-buffering-issue) was applied that resulted in changes to several functions. Previously, these functions could not return errors, but now they can. The functions affected by this change include:

* `ren::ready`
* `ren::unready`
* `ren::Renderer::draw`

## Enhancements

### Fullscreen Rendering Support

Version 3.0.0 introduces support for creating a fullscreen renderer using the new `Renderer::fullscreen` constructor.

Before:
```rust
// Fullscreen rendering was not possible or not supported.
```

v3.0.0:
```rust
use feather_tui as tui;

tui::ren::Renderer::fullscreen()?;
```

### New Separator Component

Version 3.0.0 introduces a new component called the `Separator`. A UI component that acts as a separator typically a horizontal line. Each `Separator` can have a different style, specified using the `SeparatorStyle` enum. There are two types of separators available: normal and dotted.

Before:
```rust
// Was not possible or not supported.
```

v3.0.0:
```rust
use feather_tui as tui;

// Create a normal separator with a solid style.
let separator = tui::cpn::Separator::normal(tui::cpn::SeparatorStyle::Solid);

// Create a dotted separator with a solid style.
let separator = tui::cpn::Separator::dotted(tui::cpn::SeparatorStyle::Solid);

// Add the separator to a container.
let mut container = tui::con::Container::new();
container.add_separator(separator);
```

### Drawing Containers Is Easier

Version 3.0.0 introduces the ability to draw a container directly without manually creating a `Renderer`. You can now use the `Container::draw` and `Container::draw_fullscreen` methods for quick, one-off rendering. However, if you need to render multiple times, it's recommended to create a `Renderer` and reuse it to draw the container. This approach is more efficient and avoids redundant setup.

Before:
```rust
use feather_tui as tui;

// Create a renderer to draw a container.
tui::ren::Renderer::new(40, 20)
    .simple_draw(
        &mut tui::con::Container::new()
            .with_header("Header")?
            .with_text("Text", None)?)?;
```

v3.0.0:
```rust
use feather_tui as tui;

// Draw the container directly using the draw method.
tui::con::Container::new()
    .with_header("Header")?
    .with_text("Text", None)?
    .draw(40, 20)?;

// You can also draw the container in fullscreen.
tui::con::Container::new()
    .with_header("Header")?
    .with_text("Text", None)?
    .draw_fullscreen()?;
```

### Clearing the Terminal

Version 3.0.0 introduces the `ren::clear` function, which allows you to clear the entire terminal screen. This function is distinct from `ren::Renderer::clear`, which only clears the renderer's buffer, not the entire terminal.

Before:
```rust
// Was not possible or not supported.
```

v3.0.0:
```rust
use feather_tui as tui;

// Clear the terminal screen.
tui::ren::clear();
```

### PartialEq For FtuiError

Version 3.0.0 introduces the ability to compare `FtuiError` enum variants.

Before:
```rust
// Was not possible or not supported.
```

v3.0.0:
```rust
use feather_tui as tui;

// Variants of the same type are considered equal.
assert_eq!(
    tui::err::FtuiError::TextFlagNoneWithOther,
    tui::err::FtuiError::TextFlagNoneWithOther);

// Variants of different types are not equal.
assert_ne!(
    tui::err::FtuiError::TextFlagNoneWithOther,
    tui::err::FtuiError::TextFlagMultipleColor);

// StdInputOutputError variants are treated as equal even if their inner errors differ.
use std::io::{Error, ErrorKind};
use tui::err::FtuiError;

assert_eq!(
    FtuiError::StdInputOutputError(Error::from(ErrorKind::NotFound)),
    FtuiError::StdInputOutputError(Error::from(ErrorKind::PermissionDenied)));
```

### Fix Extra Newline

Version 3.0.0 fixes a bug where an extra newline was added at the end when drawing to the terminal with `Renderer::draw`.

### Fix Stdout Buffering Issue

Version 3.0.0 resolves a bug where the `ren::ready` and `ren::unready` functions would not take effect immediately due to `stdout` buffering. However, this fix also introduces a [breaking change](https://github.com/Nongtajkrub/Feather-Tui/wiki/Changes#more-function-can-now-return-error).

### Documentation Improvements

Updated and enhanced the documentation for better clarity and comprehensiveness.

# 🟢 v3.1.0

## Enhancements

### Deprecated Method

The method `Container::with_selector_dotted` has been deprecated due to a typo in its name. The correct method is now available as `Container::with_separator_dotted`.

Before:
```rust
// Still works, but this method name is incorrect.
tui::con::Container::new().with_selector_dotted(tui::cpn::SeparatorStyle::Solid);
```

v 3.1.0:
```rust
// This will produce a deprecation warning.
tui::con::Container::new().with_selector_dotted(tui::cpn::SeparatorStyle::Solid);

// Use the corrected method name instead:
tui::con::Container::new().with_separator_dotted(tui::cpn::SeparatorStyle::Solid);
```

---

# 🟢 v3.1.1

## Enhancements

### Documentation

Expanded documentation for the `container` module to improve clarity and usability.

### Update README

Updated the license badge in the `README` from `MIT` to `Apache-2.0` to reflect the new license accurately.

---

# 🟢 v4.0.0

### Sorry

First of all, I want to say sorry for taking this long to release a new update. School just started again, so I've been quite busy lately. I'm also the only maintainer of this crate, so writing documentation and the changelog takes a lot of time. if I made some mistakes I'm sorry.

## Breaking Changes

### Shorthen Module Name Not Default

As of version 4.0.0, module names in `feather_tui` are no longer shortened by default. If you want to use shortened module names (e.g. `cpn` instead of `component`), you must explicitly enable the optional `shorten_mod_name` feature.

Before:
```rust
use feather_tui as tui;

// Shortened module names were enabled by default.
tui::cpn::...;
```

v4.0.0:
```rust
use feather_tui as tui;

// Full module names are used by default.
tui::component::...;

// To enable shortened names like `cpn`, activate the `shorten_mod_name` feature.
tui::cpn::...;
```

### Component Module No Longer Have Submodules.

As of version 4.0.0, the `component` module no longer contains submodules. Instead, all components can now be accessed directly.

Before:
```rust
use feather_tui as tui;

// Accessing components through submodules.
tui::components::header::Header::...
tui::components::option::Option::...
tui::components::text::Text::...
tui::components::separator::Separator::...
tui::components::selector::Selector::...
```

v4.0.0:
```rust
use feather_tui as tui;

// Components are now accessed directly.
// Accessing components through submodules no longer work!
tui::components::Header::...
tui::components::Option::...
tui::components::Text::...
tui::components::Separator::...
tui::components::Selector::...
```

### Selector Is Now Considered a Component

As of version 4.0.0, the `Selector` is now treated as a component. This means you must access it via the `components` module unless you have enabled the optional `reduce_abstraction` feature.

Before:
```rust
use feather_tui as tui;

// Acessing the `Selector`.
tui::selector::...;
```

v4.0.0
```rust
use feather_tui as tui;

// Acessing the `Selector`.
tui::components::...;
```

### Creating Container

As of version 4.0.0, `Container` must now be created using the `ContainerBuilder`. However it maintain a similar structure to how containers were previously created.

Before:
```rust
Container::new()
    .with_header(...)?
    .with_option(...)?
    .with_option(...)?
    .with_separator_normal(...)
    .with_text(...)?
    .with_text(...)?
    .with_selector(...);
```

v4.0.0:
```rust
ContainerBuilder::new()
    .header(...)?
    .option(...)?
    .option(...)?
    .separator_normal(...)
    .text(...)?
    .text(...)?
    .selector(...)
    .build();
```

### New SelectorNoTriggers Error

As of version 4.0.0, `Selector` components can now be created without any triggers. To support this, a new error variant has been introduced called `SelectorNoTriggers`. It occurs when attempting to use `Selector` functionality that requires triggers, but the `Selector` does not have one.

Before:
```rust
// Error does not exsit.
```

v4.0.0:
```rust
// Create a `Selector` component with no triggers.
let mut selector = Selector::no_triggers();

// Attempting to use functionality that requires triggers.
// This results in the error.
selector.up_trig_mut()?;
```

### New ContainerNoComponentById Error

As of version 4.0.0, you can now query `Option` and `Text` components within a `Container` by their assigned IDs. To support this functionality, a new error type has been introduced called `ContainerNoComponentById`. it occurs when attempting to query a component by its ID, but no such component exists in the container.

Before:
```rust
// Error does not exsit.
```

v4.0.0:
```rust
// Create an empty container.
let mut container = ContainerBuilder::new().build();

// Attempt to query using a non-existent ID.
// This results in the error.
container.option(172)?;
```

### Method Visibility Changes

`Selector::looper` had it's visibility reduced from public to private, meaning it is no longer accessible to you (If someone need this to be public for some reason tell me).

### Deprecated Method Remove

As of version 4.0.0, the previously deprecated method `Container::with_selector_dotted` has been removed.

## Enhancements

### Documentation (This took me days)

If you're wondering why this update took so long, it's because I had to spend a lot of time updating and adding documentation. However, most of the API is now documented (They might be some mistakes in the documentation).

Before: `61.54%` documentation coverage.  
v4.0.0: `98.98%` documentation coverage.  

### Create Selector Without Triggers.

As of version 4.0.0, it is now possible to create a `Selector` component without any triggers using the new `Selector::no_triggers` constructor. This allows for greater flexibility when building selectors that do not rely on trigger-based behavior.

Before:
```rust
// Was not possible or not supported.
```

v4.0.0:
```rust
let _ = Selector::no_triggers();
```

### Manual Selector Control Without Triggers

As of version 4.0.0, it is now possible to use a `Selector` without any triggers by manually controlling it using the methods `Container::selector_up`, `Container::selector_down`, and `Container::selector_select`.

Before:
```rust
// Was not possible or not supported.
```

v4.0.0:
```rust
// Create a `Container` with two `Option` components and a `Selector` without triggers.
let mut container = ContainerBuilder::new()
    .option(...)?
    .option(...)?
    .selector_no_triggers()
    .build();

// Move the selector down.
container.selector_down()?;

// Move the selector up.
container.selector_up()?;

// Select the currently highlighted option.
container.selector_select()?;
```

### Option Without Callback.

As of version 4.0.0, it is now possible to create an `Option` component without providing a `Callback`. To check the selection state, you can use the `Option::is_selc` method.

Before:
```rust
// Was not possible or not supported.
```

v4.0.0:
```rust
// Create an `Option` component without a `Callback`.
let option = Option::new(..., None)?;

// Check whether the `Option` is selected.
if option.is_selc() {
    ...
}
```

### Change Text Component Label

As of version 4.0.0, you can now update the label of a Text component using the `Text::set_label` method. This allows dynamic modification of text content after the component has been created.

Before
```rust
// Was not possible or not supported.
```

v4.0.0:
```rust
// Create a `Text` component with the label "Old Label".
let text = Text::new("Old Label", ...)?;

// Update the label to "New Label".
text.set_label("New Label");
```

### Query For Components In Container

As of version 4.0.0, you can now query `Option` and `Text` components within a `Container` by their assigned IDs. This allows for direct access and manipulation of specific components after construction. However the current system for managing and storing component IDs is still a work in progress and may be improved in future versions for better usability and reliability.

Before:
```rust
// Was not possible or not supported.
```

v4.0.0:
```rust
// Prepare variables to store component IDs.
let (mut option_id, mut text_id) = (0u16, 0u16);

// Build a `Container` with an `Option`, `Text`, and `Selector` component.
// The IDs of the `Option` and `Text` components are captured during construction.
let container = tui::ContainerBuilder::new()
    .option_id(..., &mut option_id)? // Capture the ID of the `Option` component
    .text_id(..., &mut text_id)?     // Capture the ID of the `Text` component
    .selector(...)                   // Add a `Selector` component (ID not capturable)
    .build();

// Use the stored IDs to interact with the components:
container.option_mut(option_id)?.is_selc();  // Check if the Option is selected
container.text_mut(text_id)?.set_label(...); // Update the Text component's label
```

### Update The Reduce Abstraction Feature

As of version 4.0.0, the optional `reduce_abstraction` feature has been updated to include newly added modules. For example, the `Separator` component introduced in a previous version was not originally covered by this feature, but is now properly included. This ensures that enabling `reduce_abstraction` will more consistently simplify the API across all supported components.

### New Example

With the new features introduced in version 4.0.0, a new example has been added to demonstrate their usage. [View the new example](https://github.com/Nongtajkrub/Feather-Tui/wiki/Examples#counter-example).

---

# 🟢 v4.1.0

## Enhancements

### New List Container Variant

> Experimental feature.

As of version 4.1.0, a new variant of a container designed to display data in a vertical list format had been added. It is scrollable, allowing it to handle a dynamic number of elements.

Example:
```markdown
1. Item one
2. Item two 
3. Item three
...
```

Before:
```rust
// Was not possible or not supported.
```

v4.1.0:
```rust
// Create a simple List container.
let mut list = ListBuilder::new().build();

// Add elements to the list.
list.add(...)?;
list.add(...)?;
```

### New Example

With the new features introduced in version 4.1.0, a new example has been added to demonstrate their usage. [View the new example](https://github.com/Nongtajkrub/Feather-Tui/wiki/Examples#simple-todo).

---

# 🟢 v5.0.0 (release candidate-1) 

> [!CAUTION]
> Change log for `v5.0.0-rc.1` is still in development. Some changes are not yet documented.  

> [!NOTE]
> A complete redesign of UI interaction in **Feather-Tui**.
>   
> All code examples are contain in a function that returns `FtuiResult<T>`.

## Breaking Changes

### Removal of Triggers, Callbacks, and Selectors

The old `trigger`/`callback`/`selector` system has been removed. Rust’s design makes traditional callback driven models awkward and unsafe for what Feather-Tui is aiming for. This led to a complete redesign of the interaction model in `v5.0.0`. Previously, UI interactions relied heavily on Triggers, Callbacks, and Selectors. While this simplified the main loop, it shifted complexity to the setup phase, making the system:

- Hard to understand and maintain.
- Restrictive (e.g., creating a simple `Todo List` required unsafe).

To address these issues, Feather-Tui now uses a main loop driven model built around managers and explicit queries.

**New Query System**

Since `v4.0.0`, Feather-Tui has had a query mechanism for components. In `v5.0.0`, this has been expanded and clarified with two new system:

- `OptionsManager` — manage and query option components.
- `TextsManager` — manage and query text components.

These replace the older ambiguous methods like `option`, `option_mut`, `text`, and `text_mut`. And since the selector is now remove, `OptionsManager` is controlling options selections instead.

> Example of old querying system.
```rust
container.option(id)?;
container.option_mut(id)?;

container.text(id)?;
container.text_mut(id)?;
```

> Example of new querying system.
```rust
// Querying options
container.options().query(id);        // Immutable query
container.options_mut().query_mut(id); // Mutable query

// Moving the selector
container.options_mut().selector_up();
container.options_mut().selector_down();
container.options_mut().selector_select();

// Querying texts
container.texts().query(id);
container.texts_mut().query(id);
```

This makes the purpose of the code much clearer and eliminates hidden behavior. It also allow for the removal of the trigger and selector.

**Comparison**

Here’s how the same task looks before and after the redesign.

> The old System (Triggers + Callbacks) required defining multiple trigger/callback functions. The setup was verbose and hard to extend. Lastly The main loop was shorter but inflexible.

```rust
use feather_tui as tui;

use tui::trg_new_trigger_func;
use tui::trigger;
use tui::trigger::Trigger;
use tui::cbk_new_callback_func;
use tui::callback;
use tui::callback::Callback;
use tui::container::ContainerBuilder;
use tui::components::TextFlags;
use tui::error::FtuiResult;
use tui::renderer::Renderer;
use tui::input::key_char;

use std::thread;
use std::time::Duration;

// Trigger function for 'w' key (move up)
trg_new_trigger_func!(up_trig_func, key_pressed, {
    match trigger::cast_arg::<Option<char>>(key_pressed)? {
        Some(c) => Ok(*c == 'w'),
        None => Ok(false),
    }
});

// Trigger function for 's' key (move down)
trg_new_trigger_func!(down_trig_func, key_pressed, {
    match trigger::cast_arg::<Option<char>>(key_pressed)? {
        Some(c) => Ok(*c == 's'),
        None => Ok(false),
    }
});

// Trigger function for 'e' key (select)
trg_new_trigger_func!(selc_trig_func, key_pressed, {
    match trigger::cast_arg::<Option<char>>(key_pressed)? {
        Some(c) => Ok(*c == 'e'),
        None => Ok(false),
    }
});

// Trigger function for 'q' key (quit)
trg_new_trigger_func!(quit_trig_func, key_pressed, {
    match trigger::cast_arg::<Option<char>>(key_pressed)? {
        Some(c) => Ok(*c == 'q'),
        None => Ok(false),
    }
});

// Callback function triggered when a menu option is selected
cbk_new_callback_func!(callback_func, argument, {
    let number = callback::cast_arg::<u32>(argument)?.to_string();

    // Show a simple confirmation message
    ContainerBuilder::new()
        .header("Callback Trigger")?
        .text(
            &format!("Option {} selected", number),
            TextFlags::COLOR_RED_BACK
        )?
        .build()
        .draw_fullscreen()?;

    // Wait 1 second before returning
    thread::sleep(Duration::from_secs(1));

    Ok(())
});

fn main() -> FtuiResult<()> {
    // Read initial key press
    let mut key_pressed = key_char()?;

    // Create a container with header, options, text, and a selector
    let mut container = ContainerBuilder::new()
        .header("Main Menu")?
        .option("Option1", Callback::new(callback_func, 1u32))?
        .option("Option2", Callback::new(callback_func, 2u32))?
        .selector(
            Trigger::new(up_trig_func, key_char),
            Trigger::new(down_trig_func, key_char),
            Trigger::new(selc_trig_func, key_char),
        )
        .build();

    let mut renderer = Renderer::fullscreen()?;
    let mut quit_trig = Trigger::new(quit_trig_func, key_char);
    let mut should_update = true;

    tui::renderer::ready()?; // Prepare the renderer

    // Main loop
    loop {
        // Get next key press
        key_pressed = key_char()?;

        // Update trigger arguments
        container.selector_mut()?.update_trig_arg(key_pressed, key_pressed, key_pressed)?;
        quit_trig.update_arg(key_pressed);

        // Quit if 'q' is pressed
        if quit_trig.check()? {
            break;
        }

        // Redraw UI if needed
        if should_update {
            renderer.clear();
            renderer.render(&mut container)?;
            renderer.draw()?;
        }

        // Check for any updates (like selection)
        should_update = container.looper()?;
    }

    tui::renderer::unready()?; // Clean up renderer
    Ok(())
}
```

> The new System (Managers + Main Loop) is shorter, more explicit, and easier to read. It is also extensible and flexible for new kinds of interactions. Lastly it is faster due to the new performance update that came with `v5.0.0`.

```rust
use feather_tui as tui;

use tui::containers::ContainerBuilder;
use tui::containers::Container;
use tui::components::TextFlags;
use tui::error::FtuiResult;
use tui::renderer::Renderer;
use tui::input::key_char;

fn create_container() -> FtuiResult<(Container, u32, u32)>{
    let (mut option1_id, mut option2_id) = (0u32, 0u32); 
    
    let container = ContainerBuilder::new()
        .header("Main Menu", TextFlags::default_header())?
        .option_id("Option1", &mut option1_id)
        .option_id("Option2", &mut option2_id)
        .build();

    Ok((container, option1_id, option2_id))
}

#[inline]
fn show_selected_option(option: u32, renderer: &mut Renderer) -> FtuiResult<()> {
    ContainerBuilder::new()
        .header("Selected Option", TextFlags::default_header())?
        .text(format!("Option {}", option), TextFlags::COLOR_RED_BACK)?
        .instant_draw(renderer)?;
    std::thread::sleep(std::time::Duration::from_secs(2));

    Ok(())
}

fn main() -> FtuiResult<()> {
    let (mut container, option1_id, option2_id) = create_container()?;
    let mut renderer = Renderer::fullscreen()?;
    let mut should_update = true;

    tui::terminal::ready()?;

    loop {
        if container.options_mut().query_mut(option1_id).unwrap().is_selc() {
            show_selected_option(1, &mut renderer)?;
            should_update = true;
        }

        if container.options_mut().query_mut(option2_id).unwrap().is_selc() {
            show_selected_option(2, &mut renderer)?;
            should_update = true;
        }
        
        if match key_char()? {
            Some('w') => container.options_mut().selector_up(), 
            Some('s') => container.options_mut().selector_down(), 
            Some('e') => container.options_mut().selector_select(), 
            Some('q') => break,
            _ => false
        } || should_update {
            renderer.draw(&mut container)?;
        } 
    }

    tui::terminal::unready()?;

    Ok(())
}
```

**Benefits of the New Design**
- Clarity: APIs are named around “query” and “manager,” making intent obvious.
- Simplicity: Less boilerplate, shorter main loops, easier learning curve.
- Flexibility: Developers now have more control over interaction logic.
- Safety: No need for unsafe code in common UI patterns.
- Performance: Faster rendering and interaction handling.

### New Options Manager

A new `OptionManager` has been introduced in `v5.0.0` to simplify the management of option components within a container. It provides a cleaner, more structured API for querying and interacting with option elements.

> How `OptionManager` work.
```rust
// Query option components
container.options().query(...);
container.options_mut().query(...);

// Move the option selector
container.options_mut().selector_up();
container.options_mut().selector_down();
container.options_mut().selector_select();
```

### New Texts Manager

A new `TextsManager` has been introduced in `v5.0.0` to simplify the management of text components within a container. It provides a cleaner, more structured API for querying and interacting with option elements.

> How `TextsManager` work
```rust
// Query text components
container.text().query(...);
container.text_mut().query_mut(...);
```

### Query Methods Now Return Option Instead of Result

Starting with `v5.0.0`, the query methods now return an `Option<T>` instead of `FtuiResult<T>`. Since these methods return value only intended to indicate the presence or absence of a value (rather than an error), returning an `Option<T>` makes the API simpler and more intuitive.

Affected methods:
* `OptionsManager::query`
* `OptionsManager::query_mut`
* `TextsManager::query`
* `TextsManager::query_mut`
* `List::find_id`
* `List::find_label`

### New Terminal Module

In `v5.0.0`, a new module named `terminal` has been introduced. Several functions that were previously part of the `renderer` module have been moved to `terminal` for better separation and a clearer API structure.

> Before
```rust
use feather_tui::renderer;

renderer::ready();
renderer::unready();
renderer::clear();
```

> `v5.0.0`
```rust
use feather_tui::terminal;

terminal::ready();
terminal::unready();
terminal::clear();
```

### Header as a Text Component
In `v5.0.0`, the dedicated `header` component has been removed. It is now represented internally as a `text` component, allowing full customization through `TextFlags`. This change gives developers more flexibility to style headers consistently with other text elements.

> Before v5.0.0:
```rust
ContainerBuilder::new()
	.header(...)?     
	.build();
```

> As of v5.0.0:
```rust
ContainerBuilder::new()
	.header(..., TextFlags::...)?
	.build();
```

You can now apply any custom styling using `TextFlags`, just like with the `text` component.

> [!IMPORTANT]
> To use the default header styling from previous versions, call `TextFlags::default_header()`.

### Remove Align Bottom

The `ALIGN_BOTTOM` flag has been removed from Feather-Tui. It has been replaced by something new called a footer, which provides a cleaner and more flexible way to handle bottom alignment.

> Creating a footer before.
```rust
ContainerBuilder::new()
    .text(..., TextFlags::ALIGN_BOTTOM)?
    .build();
```

> Creating a footer in `v5.0.0`
```rust
ContainerBuilder::new()
    .footer(..., ...)?
    .build();
```

### New Containers Module

Prior to `v5.0.0`, container types were scattered across the main module. They are now organized under a dedicated containers submodule, making the API more structured and easier to navigate.

> How to access different containers before.
```rust
// `...` represents the container name
use feather_tui::...;
```

```rust
// `...` represents the container name
use feather_tui::containers::...;
```

### Unified Rendering Process

Previously, the `Renderer` used separate methods to draw different types of containers. For example, to render a list container you would call `render_list`, while standard containers used `render_container`. This resulted in a more fragmented and verbose drawing process. To simplify and streamline container rendering, we introduced a single unified method called `draw` that can render any container directly onto the terminal in one step. This is possible due to the new `Renderable` enum.

> [!CAUTION]
> The `renderable` parameter for the `draw` method must be provided as either a mutable reference or an owned value. If you encounter an error mentioning `&mut &mut ...` or something similar, you’ll need to **reborrow** the inner value (e.g., `&mut *value`).


> How drawing different containers was.
```rust
// Drawing a standard container
renderer.clear();
renderer.render_container(&mut container)?;
renderer.draw()?;

// Drawing a list
renderer.clear();
renderer.render_list(&mut list)?;
renderer.draw()?;
```

> How drawing different containers is now.
```rust
// Drawing a standard container
renderer.draw(&mut container)?;

// Drawing a list
renderer.draw(&mut list)?;
```

### New Instant Draw

Previously, containers were instantly drawn after creation by their builder using either the `draw` or `draw_fullscreen` methods. These methods created a new renderer behind the scenes each time they were called, which introduced unnecessary performance overhead. In `v5.0.0`, these methods have been removed and replaced by the new `instant_draw` method. This method requires you to provide an existing Renderer instance, avoiding hidden allocations and improving rendering efficiency.

> Using `draw` and `draw_fullscreen` before.
```rust
// Draw with a fixed width and height
ContainerBuilder::new()
    .draw(..., ...);

// Draw fullscreen
ContainerBuilder::new()
    .draw_fullscreen();
```

> Using `instant_draw` in `v5.0.0`.
```rust
// Draw with a fixed width and height
let mut renderer_width_height = Renderer::new(..., ...)?;

ContainerBuilder::new()
    .instant_draw(&mut renderer_width_height)?;

ContainerBuilder::new()
    .instant_draw(Renderer::new(..., ...)?)?;

// Draw fullscreen
let mut renderer_fullscreen = Renderer::fullscreen()?;

ContainerBuilder::new()
    .instant_draw(&mut renderer_fullscreen)?;

ContainerBuilder::new()
    .instant_draw(Renderer::fullscreen()?)?;
```

### Removal of Explicit Builder Methods

Prior to `v5.0.0`, builders provided explicit methods that allowed users to pass in pre built components directly, rather than supplying the arguments needed to construct them. However, with the changes in `v5.0.0`, component constructors have been made private. As a result, creating pre built components outside the builder is no longer possible, and these explicit methods have been removed.

> How explicit methods were use.
```rust
ContainerBuilder::new()
    .text_expl(Text::new(..., ...))?;
```

> Explicit methods are now remove.
```rust
ContainerBuilder::new()
    .text(..., ...);
```

### Input Method Renamed

The method for accepting user input has been renamed from `line` to `prompt`. This new name is clearer and better reflects the method’s purpose: prompting the user for input.

> How prompting the user for an input was like.
```rust
line(...)?;
```
> How it is in `v5.0.0`.
```rust
prompt(...)?;
```

### Component Visibility Update

The visibility of components constructor has been changed from public to private. Previously, users could manually create components through their constructors, but this is no longer necessary and often led to confusion.

> How the component's constructors could be used before.
```rust
ContainerBuilder::new()
    .text_expl(Text::new(..., ...;;)?)
    .build();
```

> Explicit methods in builders are now removed. Therefore, the component's constructors are unnecessary.
```rust
ContainerBuilder::new()
    .text(..., ...)?
    .build();
```

### Removal Of All Optional Features

The optional features `reduce_abstraction` and `shorten_mod_name` have been removed. These features caused confusion and unnecessarily cluttered the crate’s module namespace when in use.

## Enhancements

### Tailwind-Like Text Styling

A new Tailwind style syntax is now available for styling text components. You can access it using the `TextFlags::tailwind` method, which accepts a string of style tokens and returns a `FtuiResult<TextFlags>` instance. This approach makes it easier to apply multiple styles in a concise, chainable way, similar to how classes are applied in Tailwind CSS.

| Code  | Description        |
|-------|--------------------|
| a-r   | Align right        |
| a-m   | Align middle       |
| c-bg  | Color background   |
| c-b   | Black color        |
| c-r   | Red color          |
| c-g   | Green color        |
| c-y   | Yellow color       |
| c-bl  | Blue color         |
| c-m   | Magenta color      |
| c-c   | Cyan color         |
| c-w   | White color        |
| s-b   | Bold style         |
| s-d   | Dim style          |
| s-i   | Italic style       |
| s-u   | Underlined style   |
| s-s   | Strikethrough style|

> A red background with bold text.
```rust
TextFlags::tailwind("c-bg c-r s-b")?;
```

> Using with `Text` component.
```rust
ContainerBuilder::new()
    .text(..., TextFlags::tailwind("c-bg c-r s-b")?)?;
```

### New Document Container

A new container variant, `Document`, has been introduced. The `Document` container is designed for displaying long-form text, such as paragraphs or articles. You can create a `Document` container using the `DocumentBuilder`.

> How document containers are create.
```rust
DocumentBuilder::new()
    .header(..., ...)?
    .flags(...)?
    .content(...)
    .footer(..., ...)?
    .build();
```

> Loads contents of a file and sets it as the document content.
```rust
DocumentBuilder::new()
    .from_file(...)? // Path to file
    .build();
```

> Scrolls document
```rust
document.scroll_up();
document.scroll_down();
```

### Crossterm Integration

In `v5.0.0`, `Crossterm` has been more deeply integrated into the project. Terminal interactions now use `Crossterm` instead of raw ANSI escape codes, improving compatibility and maintainability. Additionally, the keyboard input polling rate has been increased for smoother and more responsive performance.

### Removal of Unnecessary Dependencies

The `num_integer` crate, previously used as a dependency in Feather-Tui, has been removed. It was deemed unnecessary, and its removal helps reduce the crate’s overall size and complexity.

### Option Component Derived

The `option` component now derived `Debug`, `Clone`, `PartialEq`, and `Eq`.

---