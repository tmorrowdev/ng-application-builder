# cre8 Web Components - Angular Integration Guide

## Overview

**@cre8_dev/cre8-wc** is a comprehensive library of presentational UI web components built with Lit Element. This library provides over 80 web components that can be seamlessly integrated into Angular applications.

## Table of Contents

- [Installation](#installation)
- [Angular Setup](#angular-setup)
- [Component Categories](#component-categories)
- [Usage Examples](#usage-examples)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Installation

Install the package via npm:

```bash
npm install @cre8_dev/cre8-wc
```

or using yarn:

```bash
yarn add @cre8_dev/cre8-wc
```

---

## Angular Setup

### Step 1: Enable CUSTOM_ELEMENTS_SCHEMA

Web components require Angular to recognize custom HTML elements. Update your Angular module:

```typescript
// app.module.ts (for Angular < 17) or app.config.ts (for Angular 17+)
import { NgModule, CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule],
  schemas: [CUSTOM_ELEMENTS_SCHEMA], // Add this line
  bootstrap: [AppComponent]
})
export class AppModule { }
```

For **Angular 17+ (Standalone Components)**:

```typescript
// app.config.ts or component file
import { ApplicationConfig, CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes)]
};

// In your standalone component:
import { Component, CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  schemas: [CUSTOM_ELEMENTS_SCHEMA], // Add this line
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent { }
```

### Step 2: Import Components in main.ts

Import the web components in your `main.ts` file:

```typescript
// main.ts
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app/app.module';

// Import all cre8 components
import '@cre8_dev/cre8-wc';

platformBrowserDynamic()
  .bootstrapModule(AppModule)
  .catch(err => console.error(err));
```

Alternatively, import specific components only:

```typescript
// main.ts
import '@cre8_dev/cre8-wc/lib/components/button/button.js';
import '@cre8_dev/cre8-wc/lib/components/card/card.js';
import '@cre8_dev/cre8-wc/lib/components/alert/alert.js';
// ... import other components as needed
```

### Step 3: TypeScript Configuration

Ensure your `tsconfig.json` includes:

```json
{
  "compilerOptions": {
    "module": "ES2020",
    "moduleResolution": "node",
    "lib": ["ES2020", "DOM"],
    "skipLibCheck": true
  }
}
```

---

## Component Categories

The cre8 Web Components library includes the following component categories:

### Layout Components
- **cre8-layout** - Main layout wrapper
- **cre8-layout-container** - Layout container
- **cre8-layout-section** - Layout section
- **cre8-grid** - Grid system
- **cre8-grid-item** - Grid item
- **cre8-linelength-container** - Line length container
- **cre8-section** - Content section

### Navigation Components
- **cre8-global-nav** - Global navigation
- **cre8-global-nav-item** - Global navigation item
- **cre8-primary-nav** - Primary navigation
- **cre8-primary-nav-item** - Primary navigation item
- **cre8-tertiary-nav** - Tertiary navigation
- **cre8-tertiary-nav-item** - Tertiary navigation item
- **cre8-utility-nav** - Utility navigation
- **cre8-utility-nav-item** - Utility navigation item
- **cre8-nav-container** - Navigation container
- **cre8-breadcrumbs** - Breadcrumb navigation
- **cre8-breadcrumbs-item** - Breadcrumb item
- **cre8-pagination** - Pagination

### UI Components
- **cre8-button** - Primary button
- **cre8-danger-button** - Danger button
- **cre8-split-button** - Split button
- **cre8-button-group** - Button group
- **cre8-card** - Card container
- **cre8-badge** - Badge
- **cre8-tag** - Tag
- **cre8-tag-list** - Tag list
- **cre8-remove-tag** - Removable tag
- **cre8-divider** - Visual divider
- **cre8-icon** - Icon component
- **cre8-logo** - Logo component
- **cre8-loading-spinner** - Loading spinner
- **cre8-skeleton-loader** - Skeleton loader

### Form Components
- **cre8-field** - Form field wrapper
- **cre8-field-note** - Field note/helper text
- **cre8-checkbox-field** - Checkbox field group
- **cre8-checkbox-field-item** - Individual checkbox
- **cre8-radio-field** - Radio button field group
- **cre8-radio-field-item** - Individual radio button
- **cre8-select** - Select dropdown
- **cre8-multi-select** - Multi-select dropdown
- **cre8-date-picker** - Date picker
- **cre8-select-tile** - Selectable tile
- **cre8-select-tile-list** - Selectable tile list

### Feedback Components
- **cre8-alert** - Alert message
- **cre8-inline-alert** - Inline alert
- **cre8-modal** - Modal dialog
- **cre8-tooltip** - Tooltip
- **cre8-popover** - Popover

### Content Components
- **cre8-heading** - Heading component
- **cre8-text-passage** - Text passage
- **cre8-text-link** - Text link
- **cre8-link** - Link component
- **cre8-link-list** - Link list
- **cre8-link-list-item** - Link list item
- **cre8-list** - Unordered/ordered list
- **cre8-list-item** - List item
- **cre8-accordion** - Accordion container
- **cre8-accordion-item** - Accordion item
- **cre8-tabs** - Tabs container
- **cre8-tab** - Individual tab
- **cre8-tab-panel** - Tab panel content

### Data Display Components
- **cre8-table** - Table component
- **cre8-table-header** - Table header
- **cre8-table-header-cell** - Table header cell
- **cre8-table-body** - Table body
- **cre8-table-row** - Table row
- **cre8-table-cell** - Table cell
- **cre8-table-object** - Table object
- **cre8-chart** - Chart component
- **cre8-progress-meter** - Progress meter
- **cre8-percent-bar** - Percent bar
- **cre8-progress-steps** - Progress steps
- **cre8-progress-steps-item** - Progress steps item

### Page Structure Components
- **cre8-header** - Page header
- **cre8-footer** - Page footer
- **cre8-main** - Main content area
- **cre8-page-header** - Page header section
- **cre8-hero** - Hero section
- **cre8-band** - Content band
- **cre8-feature** - Feature section

### Menu Components
- **cre8-dropdown** - Dropdown menu
- **cre8-dropdown-item** - Dropdown item
- **cre8-submenu** - Submenu
- **cre8-submenu-item** - Submenu item

---

## Usage Examples

### Basic Button

```html
<!-- app.component.html -->
<cre8-button>Click Me</cre8-button>
<cre8-button variant="secondary">Secondary</cre8-button>
<cre8-danger-button>Delete</cre8-danger-button>
```

### Card Component

```html
<cre8-card>
  <h3 slot="header">Card Title</h3>
  <p>This is the card content.</p>
  <cre8-button slot="footer">Learn More</cre8-button>
</cre8-card>
```

### Alert Messages

```html
<cre8-alert type="success">
  Operation completed successfully!
</cre8-alert>

<cre8-alert type="warning">
  Please review your information.
</cre8-alert>

<cre8-alert type="error">
  An error occurred. Please try again.
</cre8-alert>
```

### Form Fields

```html
<cre8-field label="Email Address" required>
  <input type="email" placeholder="Enter your email" />
  <cre8-field-note>We'll never share your email.</cre8-field-note>
</cre8-field>

<cre8-checkbox-field legend="Preferences">
  <cre8-checkbox-field-item name="newsletter" value="yes">
    Subscribe to newsletter
  </cre8-checkbox-field-item>
  <cre8-checkbox-field-item name="updates" value="yes">
    Receive product updates
  </cre8-checkbox-field-item>
</cre8-checkbox-field>
```

### Navigation

```html
<cre8-primary-nav>
  <cre8-primary-nav-item href="/" active>Home</cre8-primary-nav-item>
  <cre8-primary-nav-item href="/about">About</cre8-primary-nav-item>
  <cre8-primary-nav-item href="/services">Services</cre8-primary-nav-item>
  <cre8-primary-nav-item href="/contact">Contact</cre8-primary-nav-item>
</cre8-primary-nav>
```

### Tabs

```html
<cre8-tabs>
  <cre8-tab slot="tab" panel="panel-1">Tab 1</cre8-tab>
  <cre8-tab slot="tab" panel="panel-2">Tab 2</cre8-tab>
  <cre8-tab slot="tab" panel="panel-3">Tab 3</cre8-tab>

  <cre8-tab-panel id="panel-1">Content for tab 1</cre8-tab-panel>
  <cre8-tab-panel id="panel-2">Content for tab 2</cre8-tab-panel>
  <cre8-tab-panel id="panel-3">Content for tab 3</cre8-tab-panel>
</cre8-tabs>
```

### Accordion

```html
<cre8-accordion>
  <cre8-accordion-item summary="First Item">
    Content for the first accordion item
  </cre8-accordion-item>
  <cre8-accordion-item summary="Second Item">
    Content for the second accordion item
  </cre8-accordion-item>
  <cre8-accordion-item summary="Third Item">
    Content for the third accordion item
  </cre8-accordion-item>
</cre8-accordion>
```

### Grid Layout

```html
<cre8-grid columns="3" gap="medium">
  <cre8-grid-item>
    <cre8-card>Item 1</cre8-card>
  </cre8-grid-item>
  <cre8-grid-item>
    <cre8-card>Item 2</cre8-card>
  </cre8-grid-item>
  <cre8-grid-item>
    <cre8-card>Item 3</cre8-card>
  </cre8-grid-item>
</cre8-grid>
```

### Modal Dialog

```html
<!-- app.component.html -->
<cre8-button (click)="openModal()">Open Modal</cre8-button>

<cre8-modal [open]="isModalOpen" (close)="closeModal()">
  <h2 slot="header">Modal Title</h2>
  <p>This is the modal content.</p>
  <cre8-button slot="footer" (click)="closeModal()">Close</cre8-button>
</cre8-modal>
```

```typescript
// app.component.ts
export class AppComponent {
  isModalOpen = false;

  openModal() {
    this.isModalOpen = true;
  }

  closeModal() {
    this.isModalOpen = false;
  }
}
```

### Table

```html
<cre8-table>
  <cre8-table-header>
    <cre8-table-row>
      <cre8-table-header-cell>Name</cre8-table-header-cell>
      <cre8-table-header-cell>Email</cre8-table-header-cell>
      <cre8-table-header-cell>Role</cre8-table-header-cell>
    </cre8-table-row>
  </cre8-table-header>
  <cre8-table-body>
    <cre8-table-row>
      <cre8-table-cell>John Doe</cre8-table-cell>
      <cre8-table-cell>john@example.com</cre8-table-cell>
      <cre8-table-cell>Admin</cre8-table-cell>
    </cre8-table-row>
    <cre8-table-row>
      <cre8-table-cell>Jane Smith</cre8-table-cell>
      <cre8-table-cell>jane@example.com</cre8-table-cell>
      <cre8-table-cell>User</cre8-table-cell>
    </cre8-table-row>
  </cre8-table-body>
</cre8-table>
```

---

## Best Practices

### 1. Event Handling

Web components emit custom events. In Angular, you can listen to them using standard event binding:

```html
<cre8-button (click)="handleClick($event)">Click Me</cre8-button>
<cre8-checkbox-field-item (change)="handleChange($event)">Option</cre8-checkbox-field-item>
```

```typescript
export class AppComponent {
  handleClick(event: Event) {
    console.log('Button clicked:', event);
  }

  handleChange(event: Event) {
    const target = event.target as HTMLInputElement;
    console.log('Checkbox changed:', target.checked);
  }
}
```

### 2. Property Binding

Use Angular property binding for dynamic values:

```html
<cre8-button [disabled]="isLoading">Submit</cre8-button>
<cre8-alert [type]="alertType">{{ alertMessage }}</cre8-alert>
```

```typescript
export class AppComponent {
  isLoading = false;
  alertType: 'success' | 'warning' | 'error' = 'success';
  alertMessage = 'Operation completed!';
}
```

### 3. Two-Way Data Binding

For form elements, you may need to handle two-way binding manually:

```html
<cre8-field label="Name">
  <input [value]="name" (input)="name = $any($event.target).value" />
</cre8-field>
```

### 4. Slots

Many components use slots for content projection:

```html
<cre8-card>
  <span slot="header">Header Content</span>
  <p>Main content goes here</p>
  <div slot="footer">Footer Content</div>
</cre8-card>
```

### 5. Styling

Web components use Shadow DOM, so global styles won't affect them. Use CSS custom properties (CSS variables) for theming:

```css
/* styles.css */
:root {
  --cre8-primary-color: #007bff;
  --cre8-secondary-color: #6c757d;
  --cre8-font-family: 'Arial', sans-serif;
}
```

### 6. Lazy Loading

For better performance, consider lazy loading components in feature modules:

```typescript
// feature.module.ts
import { NgModule, CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';
import { CommonModule } from '@angular/common';

@NgModule({
  imports: [CommonModule],
  schemas: [CUSTOM_ELEMENTS_SCHEMA]
})
export class FeatureModule {
  constructor() {
    // Import components only when this module loads
    import('@cre8_dev/cre8-wc/lib/components/table/table.js');
    import('@cre8_dev/cre8-wc/lib/components/chart/chart.js');
  }
}
```

---

## Troubleshooting

### Components Not Rendering

**Issue**: Components appear as undefined elements or don't render.

**Solution**:
1. Ensure you've added `CUSTOM_ELEMENTS_SCHEMA` to your module or component
2. Verify the import statement in `main.ts` is executed before bootstrapping
3. Check the browser console for import errors

### TypeScript Errors

**Issue**: TypeScript shows errors for web component elements.

**Solution**: Create a custom type definition file:

```typescript
// src/custom-elements.d.ts
declare namespace JSX {
  interface IntrinsicElements {
    'cre8-button': any;
    'cre8-card': any;
    'cre8-alert': any;
    // Add other components as needed
  }
}
```

### Styling Issues

**Issue**: Global CSS doesn't affect web components.

**Solution**: Web components use Shadow DOM. Use CSS custom properties or the component's exposed CSS parts:

```css
/* Use CSS custom properties */
cre8-button {
  --button-bg-color: blue;
  --button-text-color: white;
}

/* Or use ::part() if the component exposes parts */
cre8-button::part(button) {
  border-radius: 8px;
}
```

### Event Handling Issues

**Issue**: Events don't trigger Angular change detection.

**Solution**: Run event handlers inside NgZone:

```typescript
import { Component, NgZone } from '@angular/core';

export class AppComponent {
  constructor(private ngZone: NgZone) {}

  handleCustomEvent(event: Event) {
    this.ngZone.run(() => {
      // Your event handling code
    });
  }
}
```

---

## Additional Resources

- **GitHub Repository**: [https://github.com/tmorrowdev/Cre8-Components](https://github.com/tmorrowdev/Cre8-Components)
- **NPM Package**: [@cre8_dev/cre8-wc](https://www.npmjs.com/package/@cre8_dev/cre8-wc)
- **Design Tokens**: [@cre8_dev/cre8-design-tokens](https://www.npmjs.com/package/@cre8_dev/cre8-design-tokens)

---

## License

BSD-3-Clause License

---

## Support

For issues and questions:
- Check the [GitHub Issues](https://github.com/tmorrowdev/Cre8-Components/issues)
- Review the component documentation in the library's Storybook (if available)

---

**Happy building with cre8 Web Components! 🚀**
