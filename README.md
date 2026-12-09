# System Design Timer

A single-file pacing timer for system design interviews. Hit Start and it
shows how many minutes have gone by and which step you should be on: Scope,
Estimates, High Level, Deep Dive, Wrap up, then your own questions.

The time budget for each step follows the four-step framework from Alex Xu's
*System Design Interview*. There are 30 and 60 minute presets. When there
isn't time for every step's maximum, each step gets as long as it can while
still leaving the minimum for the steps after it.

Everything runs in your browser. There are no external scripts, fonts or
stylesheets, no network calls and nothing is saved between visits.

## Features

- **Timeline** - a "You" bar fills up as time passes, above a colour-coded
  plan of every step, so you can see at a glance whether you're on schedule
- **Step nudges** - the card flashes and a "Move on to: Deep Dive" message
  pops up when it's time for the next step, and the clock turns red if you
  run over
- **Tab title** - shows the elapsed minutes and the current step, so you can
  keep track from another tab or window
- **Calculator** - a built-in calculator that works like the macOS one, for
  back-of-the-envelope estimates. You can type into it from the keyboard and
  drag it anywhere on the page

...and a few more worth finding on your own.

## Run it locally

Just open [index.html](index.html) in a browser by double-clicking it.

No server, no build and nothing to install.


# About

I'm Filipe Albero Pomar, an engineering manager in London. Still writing code by night, some badly, mostly on purpose. More about me (and my AI Twin) at [alpomar.dev](https://alpomar.dev)
