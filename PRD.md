# Product Requirements Document (PRD): Pixel Blender v1.5

## 1. Introduction & Vision
Pixel Blender is a simple, intuitive, offline-first web tool for creators to instantly calculate the precise "tint" color needed to change a base color into a target color using multiplicative blending. The vision is to be the go-to, frictionless utility for this common creative task.

## 2. Target Audience
-   **Indie Game Developers & Pixel Artists:** Users of Tiled, Godot, Unity, etc.
-   **Web Designers & Developers:** Professionals working with CSS filters, SVG, or canvas.
-   **Digital Artists & Illustrators:** Creatives using "Multiply" layers in Photoshop, Procreate, etc.

## 3. Core Problem
Manually guessing the correct tint color for an asset is a frustrating process of trial-and-error that breaks the creative flow.

## 4. The Solution: Core Functionality
A single-page web application that takes a `Base Color` and a `Target Color` and outputs the exact `Tint Color` needed to achieve the transformation.

## 5. Features (v1.5 Complete)

| Feature ID | Feature Name | Description | Priority |
| :--- | :--- | :--- | :--- |
| F-01 | **Color Inputs** | Two sections for Base and Target colors with text fields and color pickers. | Must-Have |
| F-02 | **Live Sync** | Text fields and color pickers are always in sync. | Must-Have |
| F-03 | **Core Calculation** | A "Blend" button that uses the multiplicative blend formula. | Must-Have |
| F-04 | **Result Display** | A clear output section with a color swatch and Hex code. | Must-Have |
| F-05 | **Responsive Design** | The app is fully usable on desktop, tablet, and mobile devices. | Must-Have |
| F-06 | **Multi-format Input** | Dropdowns to switch input format between HEX, RGB, and HSL. | Must-Have |
| F-07 | **Theming** | A toggle switch for Light and Dark modes (defaults to Dark). | Must-Have |
| F-08 | **Background Preview** | The "Blend" button also toggles the page background to the result color. | Must-Have |
| F-09 | **Card Aspect Ratio** | The main container maintains a playing card-like aspect ratio on larger screens. | Must-Have |
| F-10 | **Licensing Footer** | Includes a footer with a link to the CC BY-NC-SA 4.0 license. | Must-Have |

## 6. Future Roadmap (Post-v1.5)
-   **Image Upload & Eyedropper:** Allow users to pick colors directly from uploaded images.
-   **Blend Mode Selector:** Add support for other blend modes (Additive, Screen, Overlay).
-   **CMYK for Print:** A toggle for print designers (approximate conversion).
-   **Palette & History:** Save and share colors or see a history of recent blends.