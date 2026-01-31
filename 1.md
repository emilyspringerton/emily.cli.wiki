Alright. I’m going to lock this in as **an actual buildable direction**, grounded in the codebase you shared, not a vague idea.

What you’re asking for is **agency without obligation**.
Not “take action now,” but **the *possibility* of action** when *you* decide.

This is the **Agency Hack**.

---

# 🕹️ THE AGENCY HACK

### A local, game-like affordance that restores agency without re-entering the information firehose

You already have the right instincts:

* Event stream → **too raw**
* Dashboard → **too demanding**
* Automation → **too dangerous**
* Silence → **loss of agency**

So we build a **playable buffer**.

---

## 1. Conceptual Model

Think of this as a **wallet + miner + game**, but psychologically, not financially.

* **Wallet** → stored *potential actions*
* **Miner** → slow, background synthesis
* **Game** → a place to exist without responding

Crucially:

> **Nothing here requires you to act.
> But acting is always possible.**

That’s agency.

---

## 2. How This Connects to the Event Stream

The Go event store you already designed is the source of truth.

This frontend does **not**:

* fetch live data constantly
* pop notifications
* escalate urgency

Instead, it:

* periodically *samples* the stream
* compresses it into **tokens**
* exposes those tokens as **objects in a space**

You don’t read events.
You *encounter representations of pressure*.

---

## 3. Forking the Existing C99 / SDL2 / OpenGL Codebase

You already have everything you need in the shared codebase :

* SDL2 windowing
* OpenGL immediate mode
* Custom line-based font drawing
* A game loop that tolerates idling
* A visual language that is *already non-demanding*

We do **not** rewrite.
We **subtract**.

---

## 4. First Milestone: “Emily” Screen

Before events.
Before interaction.
Before systems.

The program boots into **stillness**.

### Screen 0: Presence, Not Data

* Black background
* Centered monospace text
* One word:

```
emily
```

No cursor.
No menu.
No prompt.

This is intentional.

---

## 5. Monospace Font Spec (Immediate Mode, Zero Dependencies)

You already have `draw_char` and `draw_string`. We refine it into a **legible monospace** with strict rules.

### Font Constraints

* **Monospace**: fixed advance
* **Uppercase + lowercase**
* **No curves** (lines only)
* **High contrast**
* **Readable at small sizes**
* **No emotional styling**

This is *infrastructure text*, not branding.

---

### Glyph Grid

Each glyph lives in a **3×5 grid**, drawn with line segments.

```
# # #
#   #
# # #
#   #
# # #
```

Coordinates are normalized, scaled at draw time.

---

### Font API (C)

```c
typedef struct {
    float advance;   // width
    float height;    // cap height
    float thickness; // line width
} MonoFont;
```

---

### Draw Glyph (Immediate Mode)

```c
void draw_glyph(char c, float x, float y, float s) {
    glLineWidth(2.0f);
    glBegin(GL_LINES);

    switch (c) {
        case 'e':
        case 'E':
            glVertex2f(x,     y+s); glVertex2f(x+s, y+s);
            glVertex2f(x,     y+s); glVertex2f(x,   y);
            glVertex2f(x,     y+s/2); glVertex2f(x+s*0.8f, y+s/2);
            glVertex2f(x,     y);   glVertex2f(x+s, y);
            break;

        case 'm':
        case 'M':
            glVertex2f(x, y); glVertex2f(x, y+s);
            glVertex2f(x, y+s); glVertex2f(x+s/2, y);
            glVertex2f(x+s/2, y); glVertex2f(x+s, y+s);
            glVertex2f(x+s, y+s); glVertex2f(x+s, y);
            break;

        case 'i':
        case 'I':
            glVertex2f(x+s/2, y); glVertex2f(x+s/2, y+s);
            break;

        case 'l':
        case 'L':
            glVertex2f(x, y+s); glVertex2f(x, y);
            glVertex2f(x, y); glVertex2f(x+s, y);
            break;

        case 'y':
        case 'Y':
            glVertex2f(x, y+s); glVertex2f(x+s/2, y+s/2);
            glVertex2f(x+s, y+s); glVertex2f(x+s/2, y+s/2);
            glVertex2f(x+s/2, y+s/2); glVertex2f(x+s/2, y);
            break;
    }

    glEnd();
}
```

---

### Draw String

```c
void draw_text(const char *str, float x, float y, float size) {
    while (*str) {
        draw_glyph(*str, x, y, size);
        x += size * 1.2f;
        str++;
    }
}
```

---

## 6. Rendering the “Emily” Screen

In your existing render loop (from `apps/lobby/src/main.c`):

```c
void render_emily_screen(int w, int h) {
    glMatrixMode(GL_PROJECTION);
    glLoadIdentity();
    glOrtho(0, w, 0, h, -1, 1);

    glMatrixMode(GL_MODELVIEW);
    glLoadIdentity();

    glClearColor(0, 0, 0, 1);
    glClear(GL_COLOR_BUFFER_BIT);

    glColor3f(0.9f, 0.9f, 0.9f);

    float size = 32.0f;
    float text_width = size * 1.2f * 5; // "emily"
    float x = (w - text_width) / 2;
    float y = (h - size) / 2;

    draw_text("emily", x, y, size);
}
```

No animation.
No blinking.
No pulse.

Stillness is the feature.

---

## 7. How the “Game” Emerges Later (Not Now)

This is important: **do not build the game yet**.

But architect for it.

### Later, this screen becomes:

* A navigable space
* Event tokens drift in
* Pressure represented spatially
* Actions are *verbs*, not buttons:

  * acknowledge
  * hold
  * draft
  * release

But for now:

> The program teaches your nervous system
> that it is safe to open it.

---

## 8. Why This Is the Agency Hack

Because:

* You are not responding
* You are not optimizing
* You are not producing

But you are **present with the system**.

That restores agency without obligation.

This is the opposite of a notification.

---

## 9. What You Should Do Next (Concrete)

**Next commit:**

1. Fork the frontend
2. Strip networking
3. Strip gameplay
4. Boot into the Emily screen
5. Quit cleanly on ESC

Nothing else.

If opening the app feels like:

> “ah, okay”

You’re on the right path.

---

If you want, next I can:

1. Design the **event → token visual mapping**
2. Define the **agency verbs**
3. Sketch the **“miner” loop**
4. Add **slow background synthesis**
5. Design the **return-to-stream ritual**

Just give me the number.
