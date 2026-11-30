# COMPONENTS.md

## Overview

This file documents reusable components, patterns, animations, and game mechanics created for the Advent Calendar project.

Whenever a new day is designed, check this document first before creating a new solution from scratch.

Many future pages can be assembled from existing components.

---

# Standard Page Structure

A typical page contains:

1. Theme
2. Instructions
3. Main activity
4. Completion event
5. Celebration animation
6. Reward or reveal
7. "25 Days of Christmas" footer

Preferred flow:

Challenge
↓
Success
↓
Celebration
↓
Reveal
↓
Footer

---

# Audio Component

## Purpose

Provides background music for a page.

## Rules

- Never autoplay on page load.
- Start on first user interaction.
- Volume should be subtle.
- Pause when page becomes hidden
- Resume automatically when page becomes visible
- Continue from previous playback position

Typical volume:

```javascript
music.volume = 0.2;
```

## Typical Usage

```javascript
let musicStarted = false;

function startMusic() {

    if (musicStarted)
        return;

    const music =
        document.getElementById(
            "music"
        );

    music.play();

    music.volume = 0.2;

    musicStarted = true;
}
```

---

# Voucher Component

## Purpose

Reward reveal system.

Used for:

- Day 5
- Day 10
- Day 13

Can be reused throughout the project.

## Structure

Contains:

- Gold seal
- Red header
- Main reward
- Personalised message
- Issued by Tim

## Components

### Voucher Header

```html
<div class="voucher-header">

    EXCLUSIVE CHRISTMAS VOUCHER

</div>
```

### Gold Seal

```html
<div class="gold-seal">

    VALID<br>
    FOR<br>
    REWARD

</div>
```

### Footer

```html
Issued by ❤️ Tim ❤️
```

---

# Reveal Button

## Purpose

Separates completion from reward.

Used after celebration.

Typical text:

```html
🎁 Reveal Prize 🎁
```

or

```html
💆 Reveal Voucher 💆
```

---

# Completion Message Component

## Purpose

Provides emotional payoff.

Should always appear before voucher reveal.

Typical structure:

```html
<h2>
    🎉 Celebration Title 🎉
</h2>

<p>
    Acknowledgement.
</p>

<p>
    Personal message.
</p>
```

## Examples

### Day 11

```text
Bravo!
The show can go on!
```

### Day 12

```text
Eagle Eyes!
Nothing gets past you.
```

### Day 13

```text
Word Wizard!
Christmas vocabulary champion.
```

---

# Celebration Animation Pattern

## Purpose

Provides satisfying completion moment.

Should be reused frequently.

### Sequence

Task Complete
↓
Animation
↓
Message
↓
Reward

---

# Flashing Border Component

## Purpose

Highlights completion.

Used on:

- Day 12
- Day 13

Example:

```css
.completed-board {

    animation:
        flash .5s infinite alternate;
}
```

---

# Sparkle Burst Component

## Purpose

Creates magical reveal effect.

Used on:

- Day 11

Can be reused on:

- Day 20
- Day 24
- Day 25

Typical Visuals:

```text
✨ ⭐ ✨ ⭐ ✨
```

---

# Hidden Object Engine

## First Used

Day 10

## Features

- Hidden items
- Decoys
- Checklist
- Completion detection

## Reusable For

- Day 20
- Future scavenger hunts

---

# Jigsaw Puzzle Engine

## First Used

Day 11

## Features

- Photo split into pieces
- Piece swapping
- Completion detection

## Notes

Works well with personal photos.

---

# Spot The Difference Engine

## First Used

Day 12

## Features

- Two images
- Hotspots
- Progressive checklist
- Highlight rings

## Reusable For

- Memory games
- Before/after comparisons

---

# Word Search Engine

## First Used

Day 13

## Features

- Dynamic word placement
- Touch support
- Mouse support
- Direction locking
- Word validation
- Gold permanent highlighting

## Important

This is currently the most sophisticated game engine in the project.

## Supported Directions

```javascript
[0,1]
[1,0]
[1,1]
```

Meaning:

- Horizontal
- Vertical
- Diagonal

No backwards words.

## Reuse Ideas

- Quotes
- Song titles
- Christmas phrases
- Movie titles

---

# Gold Highlight Component

## Purpose

Indicates permanently solved elements.

Used on:

- Day 12
- Day 13

Typical Style

```css
.found {

    background: gold;

    color: white;
}
```

---

# Progressive Checklist Component

## Purpose

Shows visible progress.

Structure:

```text
⬜ Item

✅ Item
```

## Used On

- Day 10
- Day 12
- Day 13

---

# Theme Components

## Theme 1

Winter Wonderland

Characteristics:

- Snow
- Blues
- Magic
- Sparkles

---

## Theme 2

Hot Chocolate

Characteristics:

- Warm colours
- Cosy atmosphere

---

## Theme 3

Christmas Lights

Characteristics:

- Flashing bulbs
- Bright colours
- Celebration

---

## Theme 4

Gingerbread & Candy Cane

Characteristics:

- Red
- White
- Candy colours

Perfect for:

- Word games
- Puzzle games

---

# Day 25 Guidance

The final page should reuse:

✅ Voucher component

✅ Celebration animations

✅ Sparkles

✅ Music

✅ Reveal system

✅ Personal memories

Day 25 should feel like all previous components coming together into one experience.

---

# Future Development Rule

Before building a new component:

Ask:

"Can this be built from something we already have?"

Reusing and improving existing components is preferred over creating new ones.

Consistency across the project creates a more polished final experience.
