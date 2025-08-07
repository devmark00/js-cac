# Diwali Theme Integration Guide for Vanika Bir Studio

## Overview
This guide will help you integrate beautiful Diwali elements into your Shopify theme, including hanging decorations, animated diyas, custom light cursor, and a traditional Diwali section.

## Files Created
1. `diwali-styles.css` - All CSS styles for Diwali elements
2. `diwali-elements.html` - HTML structure for Diwali decorations

## Step-by-Step Integration

### Step 1: Upload CSS File
1. Go to your Shopify Admin → Online Store → Themes
2. Click "Actions" → "Edit code" on your current theme
3. In the Assets folder, click "Add a new asset"
4. Upload the `diwali-styles.css` file

### Step 2: Include CSS in Theme
Add this line to your `layout/theme.liquid` file in the `<head>` section:
```liquid
{{ 'diwali-styles.css' | asset_url | stylesheet_tag }}
```

### Step 3: Add Hanging Decorations
In your `layout/theme.liquid` file, add the hanging decorations right after the opening `<body>` tag:

```html
<!-- Diwali Hangings -->
<div class="diwali-hangings">
  <div class="hanging">
    <div class="hanging-string"></div>
    <div class="hanging-flower"></div>
  </div>
  <div class="hanging">
    <div class="hanging-string"></div>
    <div class="hanging-flower"></div>
  </div>
  <div class="hanging">
    <div class="hanging-string"></div>
    <div class="hanging-flower"></div>
  </div>
  <div class="hanging">
    <div class="hanging-string"></div>
    <div class="hanging-flower"></div>
  </div>
  <div class="hanging">
    <div class="hanging-string"></div>
    <div class="hanging-flower"></div>
  </div>
  <div class="hanging">
    <div class="hanging-string"></div>
    <div class="hanging-flower"></div>
  </div>
  <div class="hanging">
    <div class="hanging-string"></div>
    <div class="hanging-flower"></div>
  </div>
  <div class="hanging">
    <div class="hanging-string"></div>
    <div class="hanging-flower"></div>
  </div>
  <div class="hanging">
    <div class="hanging-string"></div>
    <div class="hanging-flower"></div>
  </div>
  <div class="hanging">
    <div class="hanging-string"></div>
    <div class="hanging-flower"></div>
  </div>
</div>
```

### Step 4: Add Diyas to Header
Find your header section (usually in `sections/header.liquid` or `layout/theme.liquid`) and add the diyas:

```html
<!-- Add this in your header section -->
<div class="diwali-diyas">
  <div class="diya">
    <div class="diya-glow"></div>
    <div class="diya-flame"></div>
    <div class="diya-base"></div>
  </div>
  <div class="diya">
    <div class="diya-glow"></div>
    <div class="diya-flame"></div>
    <div class="diya-base"></div>
  </div>
  <div class="diya">
    <div class="diya-glow"></div>
    <div class="diya-flame"></div>
    <div class="diya-base"></div>
  </div>
</div>
```

### Step 5: Add Traditional Diwali Section
You can add this section to any page. For the homepage, add it to `templates/index.liquid`:

```html
<section class="diwali-section diwali-spacing">
  <div class="diwali-content">
    <div class="diwali-decorative-border">
      <h2 class="diwali-title">Festival of Lights</h2>
      <div class="rangoli-pattern"></div>
      <div class="rangoli-pattern"></div>
      <div class="rangoli-pattern"></div>
      <p class="diwali-message">
        May this Diwali illuminate your path with joy, prosperity, and endless blessings. 
        Just as each diya spreads light into the darkness, may your journey be filled with 
        radiant moments and beautiful discoveries.
      </p>
      <div class="diwali-diyas" style="justify-content: center;">
        <div class="diya">
          <div class="diya-glow"></div>
          <div class="diya-flame"></div>
          <div class="diya-base"></div>
        </div>
        <div class="diya">
          <div class="diya-glow"></div>
          <div class="diya-flame"></div>
          <div class="diya-base"></div>
        </div>
        <div class="diya">
          <div class="diya-glow"></div>
          <div class="diya-flame"></div>
          <div class="diya-base"></div>
        </div>
        <div class="diya">
          <div class="diya-glow"></div>
          <div class="diya-flame"></div>
          <div class="diya-base"></div>
        </div>
        <div class="diya">
          <div class="diya-glow"></div>
          <div class="diya-flame"></div>
          <div class="diya-base"></div>
        </div>
      </div>
    </div>
  </div>
</section>
```

## Features Included

### ✨ Custom Light Cursor
- Automatically applied to the entire website
- SVG-based light/star cursor design
- Golden color scheme matching Diwali theme

### 🏮 Hanging Decorations
- 10 hanging flower decorations across the top
- Gentle swaying animation
- Responsive design (fewer on mobile)
- Fixed positioning, won't interfere with scrolling

### 🪔 Animated Diyas
- Realistic oil lamp design
- Flickering flame animation
- Glowing effect around each flame
- Perfect for header placement

### 🎨 Traditional Diwali Section
- Dark, festive background with sparkle effects
- Rangoli pattern decorations
- Traditional message
- Decorative golden borders
- Plenty of breathing space

## Customization Options

### Colors
You can customize the color scheme by modifying these CSS variables in the file:
- `#FFD700` - Primary gold
- `#FF8C00` - Orange accent
- `#FF6B35` - Red-orange
- `#2C1810` - Dark brown background

### Text Content
Modify the Diwali message in the HTML section to match your brand voice.

### Animation Speed
Adjust animation durations in the CSS:
- Hanging sway: `3s` (line with `animation: sway`)
- Flame flicker: `1.5s` (line with `animation: flicker`)
- Glow effect: `2s` (line with `animation: glow`)

## Mobile Responsiveness
- Hangings are reduced on mobile devices for better performance
- Diya sizes are adjusted for smaller screens
- Section padding is optimized for mobile viewing
- Text sizes scale appropriately

## Performance Notes
- All animations use CSS transforms for optimal performance
- SVG cursor is embedded as data URI (no additional requests)
- Responsive design ensures good mobile experience
- Minimal impact on page load speed

## Removal Instructions
When you want to remove the Diwali theme:
1. Remove the CSS link from `layout/theme.liquid`
2. Remove the HTML elements from your templates
3. Delete the `diwali-styles.css` file from Assets

## Support
If you need help with integration or customization, feel free to ask for assistance!

---
*Happy Diwali! May your website shine as bright as the festival of lights! 🪔✨*