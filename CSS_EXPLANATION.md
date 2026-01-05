# CSS Explanation Guide for Simple Website

## Universal Selector (`*`)
```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```
- **`*`** - Selects ALL HTML elements on the page
- **`margin: 0`** - Removes default spacing around all elements (browsers add default margins)
- **`padding: 0`** - Removes default internal spacing from all elements
- **`box-sizing: border-box`** - Makes width/height include padding and border (makes sizing easier)
  - Without this: element width = width + padding + border
  - With this: element width = specified width (padding/border included)

---

## Body Styling
```css
body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    line-height: 1.6;
    color: #333;
}
```
- **`font-family`** - Sets the font. Uses first available font from the list (fallback system)
- **`line-height: 1.6`** - Sets spacing between lines (1.6 = 160% of font size) for better readability
- **`color: #333`** - Sets text color to dark gray (almost black but softer)

---

## Header Styling
```css
header {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    padding: 1rem 0;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}
```
- **`background: linear-gradient(...)`** - Creates a gradient background
  - `135deg` - Gradient direction (135 degrees = diagonal from top-left to bottom-right)
  - `#667eea 0%` - Starting color (light purple) at 0%
  - `#764ba2 100%` - Ending color (dark purple) at 100%
- **`color: white`** - Text color inside header
- **`padding: 1rem 0`** - Adds space inside header (top/bottom: 1rem, left/right: 0)
  - `1rem` = 16px by default
- **`box-shadow: 0 2px 5px rgba(0,0,0,0.1)`** - Adds shadow effect
  - `0` - Horizontal offset (0 = no left/right shift)
  - `2px` - Vertical offset (shadow goes down 2px)
  - `5px` - Blur radius (how soft the shadow is)
  - `rgba(0,0,0,0.1)` - Shadow color (black with 10% opacity = very subtle)

---

## Navigation (nav)
```css
nav {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0 2rem;
}
```
- **`max-width: 1200px`** - Maximum width (prevents content from being too wide on large screens)
- **`margin: 0 auto`** - Centers the element horizontally
  - `0` = top/bottom margin
  - `auto` = left/right margin (automatically calculates to center)
- **`display: flex`** - Makes it a flexbox container (for easy layout)
- **`justify-content: space-between`** - Distributes items with space between them (logo on left, menu on right)
- **`align-items: center`** - Vertically centers items in the flex container
- **`padding: 0 2rem`** - Adds horizontal padding (left/right: 2rem, top/bottom: 0)

---

## Logo Styling
```css
.logo {
    font-size: 1.5rem;
    font-weight: bold;
}
```
- **`font-size: 1.5rem`** - Text size (1.5 × 16px = 24px)
- **`font-weight: bold`** - Makes text thicker/bolder

---

## Navigation List (nav ul)
```css
nav ul {
    list-style: none;
    display: flex;
    gap: 2rem;
}
```
- **`list-style: none`** - Removes bullet points from list items
- **`display: flex`** - Makes list items display in a row (horizontal)
- **`gap: 2rem`** - Adds space between list items (32px)

---

## Navigation Links (nav a)
```css
nav a {
    color: white;
    text-decoration: none;
    transition: opacity 0.3s;
}
```
- **`color: white`** - Link text color
- **`text-decoration: none`** - Removes underline from links
- **`transition: opacity 0.3s`** - Smooth animation when opacity changes (takes 0.3 seconds)

---

## Navigation Links Hover Effect
```css
nav a:hover {
    opacity: 0.8;
}
```
- **`:hover`** - Applies styles when mouse hovers over the link
- **`opacity: 0.8`** - Makes link 80% visible (slightly transparent/faded effect)

---

## Hero Section
```css
.hero {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    text-align: center;
    padding: 4rem 2rem;
}
```
- **`background`** - Same gradient as header
- **`color: white`** - White text
- **`text-align: center`** - Centers text horizontally
- **`padding: 4rem 2rem`** - Large padding (top/bottom: 4rem, left/right: 2rem)

---

## Hero Heading
```css
.hero h1 {
    font-size: 3rem;
    margin-bottom: 1rem;
}
```
- **`font-size: 3rem`** - Very large text (48px)
- **`margin-bottom: 1rem`** - Space below heading (16px)

---

## Hero Paragraph
```css
.hero p {
    font-size: 1.2rem;
    margin-bottom: 2rem;
}
```
- **`font-size: 1.2rem`** - Slightly larger than normal text (19.2px)
- **`margin-bottom: 2rem`** - Space below paragraph (32px)

---

## Button Styling (.btn)
```css
.btn {
    display: inline-block;
    padding: 0.75rem 2rem;
    background: white;
    color: #667eea;
    text-decoration: none;
    border-radius: 5px;
    font-weight: bold;
    transition: transform 0.3s, box-shadow 0.3s;
}
```
- **`display: inline-block`** - Allows width/height while staying inline (like a button)
- **`padding: 0.75rem 2rem`** - Internal spacing (top/bottom: 0.75rem, left/right: 2rem)
- **`background: white`** - White background
- **`color: #667eea`** - Purple text color
- **`text-decoration: none`** - No underline
- **`border-radius: 5px`** - Rounds the corners (5px radius)
- **`font-weight: bold`** - Bold text
- **`transition`** - Smooth animation for transform and box-shadow changes

---

## Button Hover Effect
```css
.btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 5px 15px rgba(0,0,0,0.2);
}
```
- **`transform: translateY(-2px)`** - Moves button up by 2px (lift effect)
- **`box-shadow`** - Adds stronger shadow on hover (appears to "lift" off page)

---

## Container (Content Wrapper)
```css
.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 4rem 2rem;
}
```
- **`max-width: 1200px`** - Maximum width (same as nav)
- **`margin: 0 auto`** - Centers content
- **`padding: 4rem 2rem`** - Adds spacing around content

---

## Section Styling
```css
.section {
    margin-bottom: 4rem;
}
```
- **`margin-bottom: 4rem`** - Space below each section (64px)

---

## Section Headings
```css
.section h2 {
    font-size: 2rem;
    margin-bottom: 1rem;
    color: #667eea;
}
```
- **`font-size: 2rem`** - Large heading (32px)
- **`margin-bottom: 1rem`** - Space below heading
- **`color: #667eea`** - Purple color

---

## Cards Container (Grid Layout)
```css
.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
    margin-top: 2rem;
}
```
- **`display: grid`** - Creates CSS Grid layout
- **`grid-template-columns: repeat(auto-fit, minmax(300px, 1fr))`** - Complex but powerful:
  - Creates columns automatically
  - Each column minimum 300px wide
  - `1fr` = takes remaining space equally
  - `auto-fit` = fits as many columns as possible
  - Result: Responsive grid (3 columns on desktop, 2 on tablet, 1 on mobile)
- **`gap: 2rem`** - Space between grid items
- **`margin-top: 2rem`** - Space above cards container

---

## Individual Card
```css
.card {
    background: white;
    border-radius: 10px;
    padding: 2rem;
    box-shadow: 0 3px 10px rgba(0,0,0,0.1);
    transition: transform 0.3s, box-shadow 0.3s;
}
```
- **`background: white`** - White background
- **`border-radius: 10px`** - Rounded corners (more rounded than button)
- **`padding: 2rem`** - Internal spacing (32px all around)
- **`box-shadow: 0 3px 10px rgba(0,0,0,0.1)`** - Subtle shadow (card appears elevated)
- **`transition`** - Smooth animation for hover effects

---

## Card Hover Effect
```css
.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 5px 20px rgba(0,0,0,0.15);
}
```
- **`transform: translateY(-5px)`** - Lifts card up 5px
- **`box-shadow`** - Stronger shadow (more dramatic lift effect)

---

## Card Heading
```css
.card h3 {
    color: #764ba2;
    margin-bottom: 1rem;
}
```
- **`color: #764ba2`** - Dark purple color
- **`margin-bottom: 1rem`** - Space below heading

---

## Footer
```css
footer {
    background: #333;
    color: white;
    text-align: center;
    padding: 2rem;
    margin-top: 4rem;
}
```
- **`background: #333`** - Dark gray background
- **`color: white`** - White text
- **`text-align: center`** - Centers text
- **`padding: 2rem`** - Internal spacing
- **`margin-top: 4rem`** - Space above footer (64px)

---

## Responsive Design (Media Query)
```css
@media (max-width: 768px) {
    /* Styles for screens smaller than 768px (tablets/mobile) */
}
```
- **`@media (max-width: 768px)`** - Applies styles only when screen width is 768px or less

### Inside Media Query:

```css
nav ul {
    flex-direction: column;
    gap: 1rem;
}
```
- **`flex-direction: column`** - Stacks menu items vertically (instead of horizontal)
- **`gap: 1rem`** - Smaller gap between items

```css
.hero h1 {
    font-size: 2rem;
}
```
- **`font-size: 2rem`** - Smaller heading on mobile (was 3rem)

```css
.cards {
    grid-template-columns: 1fr;
}
```
- **`grid-template-columns: 1fr`** - Single column (cards stack vertically on mobile)

---

## Summary of Key CSS Concepts Used:

1. **Flexbox** (`display: flex`) - For horizontal layouts
2. **CSS Grid** (`display: grid`) - For responsive card layouts
3. **Gradients** (`linear-gradient`) - For colorful backgrounds
4. **Transitions** - For smooth animations
5. **Hover Effects** (`:hover`) - For interactive elements
6. **Box Shadow** - For depth/elevation
7. **Media Queries** - For responsive design
8. **Box Sizing** - For easier sizing calculations
9. **Centering** (`margin: 0 auto`) - For centering content
10. **Rem Units** - For scalable sizing (relative to root font size)

