---

# 0️⃣ Setup

To install Feather-Tui run the following command in your project directory:
```sh
cargo add feather-tui
```

Alternatively, you can manually add this line to your `Cargo.toml`:
```toml
feather-tui = "0.2.4"
```

Once installed, import the library. To make it easier to work with, we’ll use tui as an alias:

```rust
use feather_tui as tui;
```

---

# 1️⃣ Simple UI

## Create A Container

Let's start by creating a simple terminal UI to understand the basics. First, we will create something called a ‘Container’, which is used to store and organize UI elements.

There are two types of elements: **components** and **helpers**.

* **Components** include `Header`, `Option`, and `Text`, each serving a different purpose.
* **Helpers** currently consist of a single element: the `Selector`, which is used to navigate and select `Option` components.

Here is how to create a container:

```rust
let mut container = tui::con::Container::new();
```

## Create Components

Now, let's add some components to the container. For now, we'll include only a `Header` and a `Text` component. Before adding them, we first need to create them.

Here is how to create a `Header` and a `Text` component:

```rust
// Create a header with a label "Hello, World".
let header = tui::cpn::hed::Header::new("Hello, World");

// Create a text with a label "This Is A Text". We will talk about TextFlags later.
let text = tui::cpn::txt::Text::new("This Is A Text", tui::cpn::txt::TextFlags::NONE);
```

## Adding Components To The Container

Finally, add both components to the container:

```rust
container.set_header(header);
container.add_text(text);
```

Alternatively we can also using method chaining to add components to `Container`:

```rust
let mut container = tui::con::Container::new()
    .with_header(tui::cpn::hed::Header::new("Hello, World"))
    .with_text(tui::cpn::txt::Text::new("This Is A Text", tui::cpn::txt::TextFlags::NONE));
```

## Create A Renderer

To render and display our UI to the terminal, we'll need a `Renderer`. 

Here is how to create a `Renderer`:

```rust
// Create a Renderer with a dimension of 40x20 characters.
let mut renderer = tui::ren::Renderer::new(40, 20);
```

## Draw The UI

There are six steps to drawing the UI. Since we've already created a `Renderer`, we only have five steps left.

### Readying The Terminal

The first step is preparing the terminal for rendering:

```rust
tui::ren::ready();
```

### Clearing The Renderer Buffer

Before rendering, we need to clear the `Renderer` buffer. This buffer holds the data that will be drawn to the screen:

```rust
renderer.clear();
```

### Rendering The Container

Next, we render the container, which populates the `Renderer` buffer with UI elements:

```rust
renderer.render(&mut container);
``` 

### Drawing The UI

Finally, we draw the UI to the terminal:

```rust
renderer.draw();
```

### Extra Step

So you can admire you terminal UI. Let's add a delay of 5 seconds before deinitializing:

```rust
std::thread::sleep(std::time::Duration::from_secs(5));
```

### Deinitializing

Finally, restores the terminal state after rendering is done:

```rust
tui::ren::unready();
```

## Full Code!

Normal version:

```rust
use feather_tui as tui;

fn main () {
    let mut container = tui::con::Container::new();

    let header = tui::cpn::hed::Header::new("Hello, World");
    let text = tui::cpn::txt::Text::new("This Is A Text", tui::cpn::txt::TextFlags::NONE);

    container.set_header(header);
    container.add_text(text);

    let mut renderer = tui::ren::Renderer::new(40, 20);

    tui::ren::ready();

    renderer.clear();
    renderer.render(&mut container);
    renderer.draw();

    std::thread::sleep(std::time::Duration::from_secs(5));
    tui::ren::unready();
}
```

Alternative version:

```rust
use feather_tui as tui;

fn main () {
    let mut container = tui::con::Container::new()
        .with_header(tui::cpn::hed::Header::new("Hello, World"))
        .with_text(tui::cpn::txt::Text::new("This Is A Text", tui::cpn::txt::TextFlags::NONE));

    let mut renderer = tui::ren::Renderer::new(40, 20);

    tui::ren::ready();

    renderer.clear();
    renderer.render(&mut container);
    renderer.draw();

    std::thread::sleep(std::time::Duration::from_secs(5));
    tui::ren::unready();
}
```

---

# 3️⃣ COMING SOON
