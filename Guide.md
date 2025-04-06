---

**This guide is only compatible with version v1.0.0 or higher of Feather-Tui!**

---

# 0️⃣ Setup

## 📥 Installing

To install Feather-Tui run the following command in your project directory:
```sh
cargo add feather-tui
```

Alternatively, you can manually add this line to your `Cargo.toml`:
```toml
feather-tui = "1.0.3"
```

## 🔄 Import

Once installed, import the library. To make it easier to work with, we’ll use `tui` as an alias:

```rust
use feather_tui as tui;
```

## 🏗️ Main Function

The main function, or the function that is the entry point for your terminal UI code, should return a `tui::err::FtuiResult<T>`. For this guide, I'll assume you're using the `main` function as the entry point for your terminal UI code. Here is how the `main` function should looks:

```rust
fn main() -> tui::err::FtuiResult<()> {
    Ok(())
}
```

---

# 1️⃣ Simple UI

Let's start by creating a simple terminal UI to understand the basics.

## 🫙 Create A Container

First, we will create something called a `Container`, which is used to store and organize UI elements.

There are two types of elements: **components** and **helpers**.

| Types          | Description                                                                                                      |
| -------------- | ---------------------------------------------------------------------------------------------------------------- |
| Components     | include `Header`, `Option`, and `Text`, each serving a different purpose.                                        |
| Helpers        | currently consist of a single element: the `Selector`, which is used to navigate and select `Option` components. |

Here is how to create a container:

```rust
let mut container = tui::con::Container::new();
```

## 🧩 Create Components

Now, let's add some components to the container. For now, we'll include only a `Header` and a `Text` component. Before adding them, we first need to create them.

Here is how to create a `Header` and a `Text` component:

```rust
// Create a header with a label "Hello, World".
let header = tui::cpn::hed::Header::new("Hello, World")?;

// Create a text with a label "This Is A Text".
// The second argument (None) is TextFlags, I'll talk about that later.
let text = tui::cpn::txt::Text::new("This Is A Text", None)?;
```

## ➕ Adding Components To The Container

Finally, add both components to the container:

```rust
container.set_header(header);
container.add_text(text);
```

## 📺 Create A Renderer

To render and display our UI to the terminal, we'll need a `Renderer`. Here is how to create a `Renderer`:

```rust
// Create a Renderer with a dimension of 40x20 characters.
let mut renderer = tui::ren::Renderer::new(40, 20);
```

## 🖌️ Draw The UI

There are six steps to drawing the UI. Since we've already created a `Renderer`, we only have five steps left.

### 🔹 Readying The Terminal

The first step is preparing the terminal for rendering:

```rust
tui::ren::ready();
```

### 🔹 Clearing The Renderer Buffer

Before rendering, we need to clear the `Renderer` buffer. This buffer holds the data that will be drawn to the screen:

```rust
renderer.clear();
```

### 🔹 Rendering The Container

Next, we render the container, which populates the `Renderer` buffer with UI elements:

```rust
renderer.render(&mut container)?;
``` 

### 🔹 Drawing The UI

Finally, we draw the UI to the terminal:

```rust
renderer.draw();
```

### 🔹 Extra Step

So you can admire you terminal UI. Let's add a delay of 5 seconds before deinitializing:

```rust
std::thread::sleep(std::time::Duration::from_secs(5));
```

### 🔹 Deinitializing

Finally, restores the terminal state after rendering is done:

```rust
tui::ren::unready();
```

## 🚩 TextFlags

Let’s add some style to our UI! Remember those `TextFlags` I mentioned earlier but didn’t go into detail about? Well, now’s the time to talk about them—they’re what you’ll use to style your Terminal UI. There are three categories of flags, totaling 19 different options. Here’s a breakdown of the categories and what each flag does:

### 🔹 Alignment

Wondering why there's no `ALIGN_LEFT`? That’s because left alignment is the default behavior.

| Flags          | Purpose                                    |
| -------------- | ------------------------------------------ |
| `ALIGN_RIGHT`  | Aligns text to the right of the renderer.  |
| `ALIGN_MIDDLE` | Centers text horizontally in the renderer. |
| `ALIGN_BOTTOM` | Aligns text to the bottom of the renderer. |

### 🔹 Colors

No `COLOR_FORE`? That’s because foreground coloring is the default.

| Flags           | Purpose                                                                 |
| --------------- | ----------------------------------------------------------------------- |
| `COLOR_BACK`    | Applies the color to the background of the text. |
| `COLOR_BLACK`   | Apply the black color to the text component.                            |
| `COLOR_RED`     | Apply the red color to the text component.                              |
| `COLOR_GREEN`   | Apply the green color to the text component.                            |
| `COLOR_YELLOW`  | Apply the yellow color to the text component.                           |
| `COLOR_BLUE`    | Apply the blue color to the text component.                             |
| `COLOR_MAGENTA` | Apply the magenta color to the text component.                          |
| `COLOR_CYAN`    | Apply the cyan color to the text component.                             |
| `COLOR_WHITE`   | Apply the white color to the text component.                            |

### 🔹 Style

| Flags           | Purpose                                           |
| --------------- | ------------------------------------------------- |
| `STYLE_BOLD`    | Make the text component **bold**                  |
| `STYLE_DIM`     | dim the text component                            |
| `STYLE_ITALIC`  | Make the text component _italic_.                 |
| `STYLE_UNDER`   | <u>Underlined</u> the text component.             |
| `STYLE_STRIKE`  | Applies ~~strike through~~ to the text component. |

## ⚠️ Terminal Compatibility

`Feather-Tui` uses [`ANSI escape sequences`](https://gist.github.com/fnky/458719343aabd01cfb17a3a4f7296797) to apply styles. However, not all terminal emulators support every sequence. This means some styles might not appear correctly depending on the terminal you're using. For the best experience and full styling support, I recommend using [`alacritty`](https://github.com/alacritty/alacritty)—it's the terminal I used to test all of `Feather-Tui`’s features.

## 🎨 Styling

You can combine as many `TextFlags` as you want using the [`bitwise OR operator`](https://en.wikipedia.org/wiki/Bitwise_operation#OR) (|). This gives you a flexible way to mix and match alignment, color, and style to suit your UI needs. Here is how you can create a text component that is aligned to the right, has the color red, and is underlined and bold:

```rust
tui::cpn::txt::Text::new(
    "This Is A Text",
    tui::cpn::txt::TextFlags::ALIGN_RIGHT |
    tui::cpn::txt::TextFlags::COLOR_RED |
    tui::cpn::txt::TextFlags::STYLE_BOLD |
    tui::cpn::txt::TextFlags::STYLE_UNDER)?;
```


## 📜 Full Code

Congratulations, we’re done! Or are we? Before we optimize our code, here’s the unoptimized version:

```rust
use feather_tui as tui;

fn main () -> tui::err::FtuiResult<()> {
    let mut container = tui::con::Container::new();

    let header = tui::cpn::hed::Header::new("Hello, World")?;
    let text = 
        tui::cpn::txt::Text::new(
            "This Is A Text",
            tui::cpn::txt::TextFlags::ALIGN_RIGHT |
            tui::cpn::txt::TextFlags::COLOR_RED |
            tui::cpn::txt::TextFlags::STYLE_BOLD |
            tui::cpn::txt::TextFlags::STYLE_UNDER)?;

    container.set_header(header);
    container.add_text(text);

    let mut renderer = tui::ren::Renderer::new(40, 20);

    tui::ren::ready();

    renderer.clear();
    renderer.render(&mut container)?;
    renderer.draw();

    std::thread::sleep(std::time::Duration::from_secs(5));
    tui::ren::unready();

    Ok(())
}
```


## 🚀 Optimization

While the code above works fine, it’s a bit too long for my taste. Let's make it more concise.

### 🔹 Adding Components To The Container

Instead of manually setting each component, we can use method chaining:

```rust
let mut container = tui::con::Container::new()
    .with_header("Hello, World")?
    .with_text("This Is A Text", None)?;
```

### 🔹 Drawing The UI

We can simplify the rendering process using `Renderer::simple_draw()`, which handles the full rendering cycle (`clear`, `render`, `draw`) in a single method call:

```rust
renderer.simple_draw(&mut container)?;
```

## 🎯 Optimized Code

Here's the optimized version of our program. This version is shorter, cleaner, and easier to read while achieving the same result:

```rust
use feather_tui as tui;

fn main() -> tui::err::FtuiResult<()> {
    tui::ren::ready();

    tui::ren::Renderer::new(40, 20)
        .simple_draw(
            &mut tui::con::Container::new()
                .with_header("Hello, World")?
                .with_text(
                    "This Is A Text",
                    tui::cpn::txt::TextFlags::ALIGN_RIGHT |
                    tui::cpn::txt::TextFlags::COLOR_RED |
                    tui::cpn::txt::TextFlags::STYLE_UNDER |
                    tui::cpn::txt::TextFlags::STYLE_BOLD)?)?;

    std::thread::sleep(std::time::Duration::from_secs(5));
    tui::ren::unready();

    Ok(())
}
```

---

# 3️⃣ COMING SOON

For the mean time here is an example.

```rust
use feather_tui as tui;

// Define trigger functions for handling keyboard input
// This macro creates a function that checks if 'w' key was pressed (for moving up)
tui::trg_new_trigger_func!(up_trig_func, key_char, {
    match tui::trg::cast_arg::<Option<char>>(key_char)? {
        Some(c) => Ok(*c == 'w'),  // Return true if 'w' is pressed
        None => Ok(false),          // Return false if no key was pressed
    }
});

// Create trigger function for moving down with 's' key
tui::trg_new_trigger_func!(down_trig_func, key_char, {
    match tui::trg::cast_arg::<Option<char>>(key_char)? {
        Some(c) => Ok(*c == 's'),  // Return true if 's' is pressed
        None => Ok(false),
    }
});

// Create trigger function for selection with 'e' key
tui::trg_new_trigger_func!(selc_trig_func, key_char, {
    match tui::trg::cast_arg::<Option<char>>(key_char)? {
        Some(c) => Ok(*c == 'e'),  // Return true if 'e' is pressed
        None => Ok(false),
    }
});

// Create trigger function for quitting with 'q' key
tui::trg_new_trigger_func!(quit_trig_func, key_char, {
    match tui::trg::cast_arg::<Option<char>>(key_char)? {
        Some(c) => Ok(*c == 'q'),  // Return true if 'q' is pressed
        None => Ok(false),
    }
});

// Define callback function that executes when a menu option is selected
tui::cbk_new_callback_func!(callback_func, argument, {
    // Convert the u32 argument to a string to display which option was selected
    let number_as_str = tui::cbk::cast_arg::<u32>(argument)?.to_string();
    
    // Create a new renderer with dimensions 40x20
    tui::ren::Renderer::new(40, 20)
        .simple_draw(
            &mut tui::con::Container::new()
                .with_header("Callback Trigger")?  // Add header to container
                .with_text(
                    &format!("Option {} selected", number_as_str),  // Display which option was selected
                    tui::cpn::txt::TextFlags::COLOR_RED_BACK)?)?;    // Red background for the text
    
    // Pause for 1 second to show the selection message
    std::thread::sleep(std::time::Duration::from_secs(1));

    Ok(())
});

// Helper function to read keyboard input
#[inline]
fn read_key() -> std::option::Option<char> {
    tui::inp::key_char().expect(tui::inp::READ_KEY_FAIL_ERRMSG)
}

fn main() -> tui::err::FtuiResult<()> {
    // Initialize key_char with the first keypress
    let mut key_char: std::option::Option<char> = read_key();
    
    // Create main container with various UI components
    let mut container = tui::con::Container::new()
        .with_header("Main Menu")?
        .with_option("Option1",tui::cbk::Callback::new(callback_func, 1u32))?
        .with_option("Option2", tui::cbk::Callback::new(callback_func, 2u32))?
        .with_text(
            "w, s, e to navigate / q to quit",
            tui::cpn::txt::TextFlags::COLOR_YELLOW_BACK |
            tui::cpn::txt::TextFlags::ALIGN_BOTTOM |
            tui::cpn::txt::TextFlags::ALIGN_RIGHT)?
        .with_selector(
            tui::slc::Selector::new(
                tui::trg::Trigger::new(up_trig_func, key_char),      // Up trigger ('w' key)
                tui::trg::Trigger::new(down_trig_func, key_char),    // Down trigger ('s' key)
                tui::trg::Trigger::new(selc_trig_func, key_char)));  // Select trigger ('e' key)
    
    // Create renderer with 40x20 dimensions
    let mut renderer = tui::ren::Renderer::new(40, 20);
    
    // Create quit trigger with 'q' key
    let mut quit_trig = tui::trg::Trigger::new(quit_trig_func, key_char);
    
    // Flag to determine if UI needs to be redrawn
    let mut should_update = true;
    
    // Initialize the renderer
    tui::ren::ready();
    
    // Main application loop
    loop {
        // Read the latest keypress
        key_char = read_key();
        
        // Update all triggers with the latest keypress
        container.selector_mut()?.update_trig_arg(key_char, key_char, key_char);
        quit_trig.update_arg(key_char);
        
        // Check if quit was triggered
        if quit_trig.check()? {
            break;  // Exit the loop if 'q' was pressed
        }
        
        // Redraw the UI if necessary
        if should_update {
            renderer.clear();                  // Clear the screen
            renderer.render(&mut container)?;  // Render the container
            renderer.draw();                   // Draw to screen
        }
        
        // Process any container events and determine if update is needed next iteration
        should_update = container.looper()?;
    }
    
    // Clean up renderer when application ends
    tui::ren::unready();

    Ok(())
}
```

---