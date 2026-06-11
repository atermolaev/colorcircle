# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Interactive color wheel (Цветовой круг) for selecting and converting colors between HSL, RGB, and HEX formats. Single-file web app — no build system, no dependencies, no package manager.

## Running the App

Open `index.html` directly in any modern browser. No build step or dev server required — works as a `file://` URL.

## Architecture

Everything lives in `index.html`: HTML structure, CSS styles, and JavaScript are all inline in a single file.

**Color model:** HSL is the primary color space. Hue = angle around the wheel (0–360°), Saturation = distance from center (0–100%), Lightness = brightness slider (0–100%, default 50%).

**Core functions:**
- `drawWheel()` — renders the canvas via pixel-by-pixel ImageData writes; called on page load and on every lightness slider change
- `hslToRgb(h, s, l)` — HSL→RGB conversion
- `toHex(r, g, b)` — RGB→HEX string
- `getColorAt(x, y)` — reads color at canvas coordinates
- `updateInfo(color)` — syncs the swatch, HEX/RGB/HSL text displays
- `getCanvasPos(e)` — normalizes mouse and touch coordinates to canvas space

**Interaction flow:** `mousemove` → live preview; `click` → locks selection; lightness `input` → full redraw.

**Canvas size:** 380×380 px (~145k pixels recalculated per draw).
