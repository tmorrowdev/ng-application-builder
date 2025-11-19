# Quick Start Guide - cre8 Web Components in Angular

Get up and running with @cre8_dev/cre8-wc in your Angular application in 5 minutes.

---

## 1. Install the Package

```bash
npm install @cre8_dev/cre8-wc
```

---

## 2. Configure Your Angular Application

### For Angular 17+ (Standalone Components)

Update your main component:

```typescript
// app.component.ts
import { Component, CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RouterOutlet],
  schemas: [CUSTOM_ELEMENTS_SCHEMA], // Add this
  templateUrl: './app.component.html',
  styleUrl: './app.component.css'
})
export class AppComponent {
  title = 'my-app';
}
```

### For Angular < 17 (Module-based)

Update your app module:

```typescript
// app.module.ts
import { NgModule, CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule],
  schemas: [CUSTOM_ELEMENTS_SCHEMA], // Add this
  bootstrap: [AppComponent]
})
export class AppModule { }
```

---

## 3. Import Web Components

Add the import to your `main.ts`:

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

**Or import specific components only:**

```typescript
// main.ts
import '@cre8_dev/cre8-wc/lib/components/button/button.js';
import '@cre8_dev/cre8-wc/lib/components/card/card.js';
import '@cre8_dev/cre8-wc/lib/components/alert/alert.js';
```

---

## 4. Use Components in Your Templates

Now you can use cre8 components anywhere in your templates:

```html
<!-- app.component.html -->
<cre8-layout>
  <cre8-main>
    <cre8-heading level="1">Welcome to My App</cre8-heading>

    <cre8-card>
      <h3 slot="header">Getting Started</h3>
      <p>You're now using cre8 Web Components in Angular!</p>
      <cre8-button slot="footer">Learn More</cre8-button>
    </cre8-card>

    <cre8-alert type="success">
      Setup completed successfully!
    </cre8-alert>
  </cre8-main>
</cre8-layout>
```

---

## 5. Handle Events

Add event handlers in your component:

```typescript
// app.component.ts
export class AppComponent {
  handleClick() {
    alert('Button clicked!');
  }
}
```

```html
<!-- app.component.html -->
<cre8-button (click)="handleClick()">
  Click Me
</cre8-button>
```

---

## Complete Example

Here's a complete working example:

### TypeScript Component

```typescript
// app.component.ts
import { Component, CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule],
  schemas: [CUSTOM_ELEMENTS_SCHEMA],
  templateUrl: './app.component.html',
  styleUrl: './app.component.css'
})
export class AppComponent {
  showAlert = false;
  count = 0;

  tasks = [
    { id: 1, title: 'Learn cre8 Web Components', done: true },
    { id: 2, title: 'Build an Angular app', done: false },
    { id: 3, title: 'Deploy to production', done: false }
  ];

  increment() {
    this.count++;
    this.showAlert = true;
    setTimeout(() => this.showAlert = false, 3000);
  }

  toggleTask(task: any) {
    task.done = !task.done;
  }
}
```

### HTML Template

```html
<!-- app.component.html -->
<cre8-layout>
  <cre8-header>
    <cre8-page-header>
      <cre8-heading level="1">My First cre8 App</cre8-heading>
    </cre8-page-header>
  </cre8-header>

  <cre8-main>
    <!-- Alert -->
    <cre8-alert
      *ngIf="showAlert"
      type="success"
      dismissible
      (close)="showAlert = false">
      Counter updated to {{ count }}!
    </cre8-alert>

    <!-- Counter Card -->
    <cre8-card>
      <h3 slot="header">Counter Example</h3>
      <p style="font-size: 2rem; text-align: center; margin: 2rem 0;">
        Count: <strong>{{ count }}</strong>
      </p>
      <div slot="footer" style="text-align: center;">
        <cre8-button (click)="increment()">
          Increment Counter
        </cre8-button>
      </div>
    </cre8-card>

    <!-- Task List -->
    <cre8-card style="margin-top: 2rem;">
      <h3 slot="header">My Tasks</h3>
      <cre8-list>
        <cre8-list-item *ngFor="let task of tasks">
          <cre8-checkbox-field>
            <cre8-checkbox-field-item
              [checked]="task.done"
              (change)="toggleTask(task)">
              <span [style.text-decoration]="task.done ? 'line-through' : 'none'">
                {{ task.title }}
              </span>
            </cre8-checkbox-field-item>
          </cre8-checkbox-field>
        </cre8-list-item>
      </cre8-list>
    </cre8-card>

    <!-- Grid Example -->
    <cre8-grid columns="3" gap="medium" style="margin-top: 2rem;">
      <cre8-grid-item>
        <cre8-card>
          <cre8-icon name="check" size="48"></cre8-icon>
          <h4>Easy to Use</h4>
          <p>Just add components to your templates</p>
        </cre8-card>
      </cre8-grid-item>
      <cre8-grid-item>
        <cre8-card>
          <cre8-icon name="zap" size="48"></cre8-icon>
          <h4>High Performance</h4>
          <p>Built with Lit for optimal speed</p>
        </cre8-card>
      </cre8-grid-item>
      <cre8-grid-item>
        <cre8-card>
          <cre8-icon name="shield" size="48"></cre8-icon>
          <h4>Accessible</h4>
          <p>WCAG compliant components</p>
        </cre8-card>
      </cre8-grid-item>
    </cre8-grid>
  </cre8-main>

  <cre8-footer>
    <p style="text-align: center;">
      Built with Angular and cre8 Web Components
    </p>
  </cre8-footer>
</cre8-layout>
```

---

## Common Components to Get Started

### Buttons

```html
<cre8-button>Primary Button</cre8-button>
<cre8-button variant="secondary">Secondary</cre8-button>
<cre8-danger-button>Delete</cre8-danger-button>
```

### Forms

```html
<cre8-field label="Name" required>
  <input type="text" [(ngModel)]="name" />
</cre8-field>

<cre8-checkbox-field legend="Preferences">
  <cre8-checkbox-field-item>Option 1</cre8-checkbox-field-item>
  <cre8-checkbox-field-item>Option 2</cre8-checkbox-field-item>
</cre8-checkbox-field>
```

### Navigation

```html
<cre8-primary-nav>
  <cre8-primary-nav-item href="/" active>Home</cre8-primary-nav-item>
  <cre8-primary-nav-item href="/about">About</cre8-primary-nav-item>
</cre8-primary-nav>
```

### Feedback

```html
<cre8-alert type="success">Success message!</cre8-alert>
<cre8-modal [open]="isOpen" (close)="isOpen = false">
  <h2 slot="header">Modal Title</h2>
  <p>Modal content here</p>
</cre8-modal>
```

### Layout

```html
<cre8-grid columns="3" gap="medium">
  <cre8-grid-item>Column 1</cre8-grid-item>
  <cre8-grid-item>Column 2</cre8-grid-item>
  <cre8-grid-item>Column 3</cre8-grid-item>
</cre8-grid>
```

---

## TypeScript Support

For better TypeScript support, create a type definition file:

```typescript
// src/custom-elements.d.ts
declare namespace JSX {
  interface IntrinsicElements {
    'cre8-button': any;
    'cre8-card': any;
    'cre8-alert': any;
    'cre8-layout': any;
    'cre8-main': any;
    'cre8-heading': any;
    'cre8-grid': any;
    'cre8-grid-item': any;
    // Add other components as needed
  }
}
```

---

## Next Steps

Now that you have the basics working:

1. **Explore Components**: Check out the [Component Reference](./COMPONENT-REFERENCE.md) for all available components
2. **Learn Advanced Patterns**: See the [Advanced Usage Guide](./ADVANCED-USAGE.md) for real-world examples
3. **Read Full Documentation**: Visit the [Complete Documentation](./README.md) for detailed information

---

## Troubleshooting

### Components not rendering?

**Check:**
1. Did you add `CUSTOM_ELEMENTS_SCHEMA` to your module/component?
2. Did you import the components in `main.ts`?
3. Are there any errors in the browser console?

### TypeScript errors?

Create the `custom-elements.d.ts` file shown above.

### Styling issues?

Remember that web components use Shadow DOM. Use CSS custom properties for theming:

```css
:root {
  --cre8-primary-color: #007bff;
  --cre8-font-family: 'Your Font', sans-serif;
}
```

---

## Need Help?

- Check the [GitHub Repository](https://github.com/tmorrowdev/Cre8-Components)
- Review the [Full Documentation](./README.md)
- Look at [Component Examples](./COMPONENT-REFERENCE.md)

---

**Happy coding! 🚀**
