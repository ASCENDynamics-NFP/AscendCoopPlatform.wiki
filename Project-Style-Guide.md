# Project Style Guide

Welcome to the Project Style Guide! This guide provides an overview of our design principles, color scheme, typography, and iconography to ensure consistency and coherence across our application.

## Color Scheme

### Primary Color
- **Color Name:** Vibrant Orange
- **Hex:** #E87121
- **Usage:** This color is used for primary actions, links, and to highlight important elements in the UI.

### Secondary Color
- **Color Name:** Soft Blue
- **Hex:** #4A90E2
- **Usage:** This color is used for secondary actions, informational elements, and as a contrasting background.

### Tertiary Color
- **Color Name:** Muted Green
- **Hex:** #7ABD91
- **Usage:** This color is used for tertiary actions, indicators of success, and to complement the primary and secondary colors.

## Typography

To ensure readability and accessibility, we have selected the following free fonts:

- **Primary Font:** Montserrat
  - Usage: Headings, Titles
  - Import: `@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600&display=swap');`

- **Secondary Font:** Roboto
  - Usage: Body Text, Descriptions
  - Import: `@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap');`

### Example
```css
:root {
  --ion-font-family: 'Roboto', sans-serif;
}

h1, h2, h3, h4, h5, h6 {
  font-family: 'Montserrat', sans-serif;
}
```

## Icons

For icons, we utilize Ionicons for their comprehensive library and seamless integration with the Ionic framework.

- **Usage:** Navigation, Actions, Indicators
- **Source:** [Ionicons](https://ionicons.com/)

## Implementation

When implementing the style guide, ensure consistency across all components. Apply the color scheme and typography to Ionic components through global styles and variables. Consistently use icons from Ionicons to maintain a coherent visual language across the app.

## Maintaining the Style Guide

This style guide is a living document and may evolve as our project grows. Contributors are encouraged to refer to this guide when creating new features or updating existing ones to maintain consistency and coherence throughout the application.