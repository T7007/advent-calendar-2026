# Advent Calendar 2026 – Project Notes

## Overview

This project is a personalised Christmas Advent Calendar built for my wife.

Each day consists of:

- A QR code
- A dedicated HTML page hosted via GitHub Pages
- A unique activity, game, memory, quiz, or experience
- Background music
- A completion moment or reveal
- Mobile-first design

The goal is not simply to reveal a gift each day. The goal is to create a daily experience that feels magical, personal, unexpected, and memorable.

---

# Repository Structure

Base URL:

https://t7007.github.io/advent-calendar-2026/

Expected structure:

- css/
- images/
- audio/

Individual day pages:

- dec01-sleighbells.html
- dec02-hotchocolate.html
- dec03-christmaslights.html
- dec04-justjoking.html
- dec05-datenight.html
- dec06-dollyquiz.html
- dec07-southerncross.html
- dec08-ourplaces.html
- dec09-movies.html
- dec10-hidden.html
- dec11-jigsaw.html
- dec12-spot.html
- dec13-wordsearch.html
- dec14-riddle.html
- dec15-memories.html
- dec16-quotes.html
- dec17-decorate.html
- dec18-snowman.html
- dec19-catch.html
- dec20-rudolph.html
- dec21-guess.html
- dec22-moviequote.html
- dec23-scratch.html
- dec24-mosaic.html
- dec25-christmas.html

---

# Design Philosophy

## Mobile First

Everything must work comfortably on a phone.

Touch interactions are more important than desktop interactions.

Avoid:

- Tiny buttons
- Hover-only effects
- Precision clicking

Prefer:

- Large touch targets
- Swipe mechanics
- Drag mechanics
- Full-width layouts

---

## Every Day Needs A "Ta-Da" Moment

A page should not simply end when the challenge is complete.

Every day should contain:

- Celebration
- Animation
- Reveal
- Message
- Voucher

Examples:

Day 11:
- Puzzle completion
- Circus lights illuminate
- Image glows
- Sparkles
- Bravo message

Day 12:
- Christmas lights flash
- Eagle Eyes celebration

Day 13:
- Candy-cane border flashes
- Word Wizard celebration
- Voucher reveal

Future pages should continue this pattern.

---

## Music

Music should generally start automatically on first user interaction.

Typical volume:

0.2

Music should never autoplay on page load.

---

## Voucher Design Standard

Current voucher style is considered the project standard.

Elements:

- Premium cream/gold background
- Dashed gold border
- Red header
- Circular gold seal
- Personalised reward
- "Issued by ❤️ Tim ❤️"

Used on:

- Day 5
- Day 10
- Day 13

Future vouchers should reuse this styling.

---

# Theme System

A loose theme approach is used.

Theme 1
Winter Wonderland

- Snow
- Blues
- Sparkles
- Magical feel

Theme 2
Hot Chocolate

- Warm colours
- Cosy feel

Theme 3
Christmas Lights

- Flashing lights
- Celebration

Theme 4
Gingerbread & Candy Cane

- Red/white colours
- Christmas sweets
- Word-search style pages

Themes can be mixed when appropriate.

---

# Completed Days

## Day 10
File:
dec10-hidden.html

Activity:
Christmas Hidden Object Game

Features:

- Christmas tree image
- Hidden objects
- Decoys
- Completion screen
- Dinner voucher
- Reveal button

Reward:

Dinner of choice voucher.

---

## Day 11
File:
dec11-jigsaw.html

Activity:
Circus Photo Jigsaw

Assets:

- images/dec11-circus.jpg
- audio/dec11-cold.mp3

Features:

- 3x3 swap puzzle
- Mobile-friendly
- Magical completion sequence

Completion:

- Puzzle glows
- Circus lights illuminate
- Sparkles
- Bravo message

Important:

One of the strongest pages created so far.

---

## Day 12
File:
dec12-spot.html

Activity:
Spot the Difference

Assets:

- dec12-left.jpg
- dec12-right.jpg
- audio/dec12-santa.mp3

Differences:

- Robot Santa Hat removed
- Tree Star removed
- Green Ball recoloured
- Rebel Logo removed
- Robot Eye changed to blue

Features:

- Hidden hotspot system
- Progressive discoveries
- Eagle Eyes celebration

Status:

Considered a masterpiece.

Avoid over-editing.

---

## Day 13
File:
dec13-wordsearch.html

Activity:
Christmas Word Search

Assets:

- audio/dec13-sleigh.mp3

Words:

- MISTLETOE
- REINDEER
- SANTA
- NUTCRACKER
- TINSEL
- CANDYCANE
- SLEIGHBELLS
- GINGERBREAD
- STOCKING
- STARLIGHT

Technical Achievement:

Created a custom drag-selection word-search engine.

Supports:

- Mouse drag
- Touch drag
- Direction locking
- Dynamic grid generation

This engine should be considered reusable.

Reward:

Massage voucher.

---

# Technical Assets Worth Reusing

## Voucher Component

Reusable on future pages.

## Celebration Screen

Reusable.

Typical flow:

Challenge Complete
↓
Animation
↓
Message
↓
Voucher

## Drag Selection Engine

Built for Day 13.

Potential reuse:

- Day 14
- Day 21
- Day 22

or any future word / quote game.

---

# Future Day Intentions

## Day 14
Riddle

Humorous and clever.

---

## Day 15
Memories

Relationship focused.

Sentimental.

---

## Day 16
Quotes

Likely identification game.

---

## Day 17
Decorate

Interactive decoration activity.

---

## Day 18
Snowman

Build-a-snowman game.

---

## Day 19
Catch

Arcade-style catching game.

---

## Day 20
Rudolph

Something more magical and discovery-focused.

---

## Day 21
Guess

Likely music or Christmas guessing game.

---

## Day 22
Movie Quote

Movie quote challenge.

---

## Day 23
Scratch

Digital scratch-card reveal.

---

## Day 24
Mosaic

Photo mosaic.

Likely emotional.

---

## Day 25
Christmas

The grand finale.

Should be the most polished page of the entire project.

Include:

- Personal message
- Photos
- Memories
- Music
- Animation
- Emotional payoff

This page should feel like the culmination of the entire calendar.

---

# Lessons Learned

1. Build mechanic first.
2. Test mechanic.
3. Add content.
4. Add celebration.
5. Add voucher.

This approach worked extremely well for Day 13 and should be reused.

Never start with styling.

Always prove the interaction first.

---

# Success Metric

The goal is not "good web pages".

The goal is:

"Every QR code feels like opening a completely different surprise."

If a day feels memorable, surprising, personal, and fun, it has succeeded.
