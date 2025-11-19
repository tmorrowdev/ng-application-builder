# cre8 Web Components - Complete Component Reference

This document provides a comprehensive reference for all 80+ components available in the @cre8_dev/cre8-wc library.

---

## Component List

### Layout Components

#### cre8-layout
Main layout wrapper for page structure.

**Tag**: `<cre8-layout></cre8-layout>`

**Usage**:
```html
<cre8-layout>
  <cre8-header slot="header">Header content</cre8-header>
  <cre8-main>Main content</cre8-main>
  <cre8-footer slot="footer">Footer content</cre8-footer>
</cre8-layout>
```

#### cre8-grid
Flexible grid system for responsive layouts.

**Tag**: `<cre8-grid></cre8-grid>`

**Common Attributes**:
- `columns` - Number of columns (1-12)
- `gap` - Gap size (small, medium, large)

**Usage**:
```html
<cre8-grid columns="3" gap="medium">
  <cre8-grid-item>Content 1</cre8-grid-item>
  <cre8-grid-item>Content 2</cre8-grid-item>
  <cre8-grid-item>Content 3</cre8-grid-item>
</cre8-grid>
```

---

### Button Components

#### cre8-button
Primary action button.

**Tag**: `<cre8-button></cre8-button>`

**Common Attributes**:
- `variant` - Button style (primary, secondary, tertiary)
- `size` - Button size (small, medium, large)
- `disabled` - Disabled state (boolean)
- `type` - Button type (button, submit, reset)

**Usage**:
```html
<cre8-button variant="primary" size="medium">Submit</cre8-button>
<cre8-button variant="secondary" disabled>Cancel</cre8-button>
```

**Angular Example**:
```typescript
// component.ts
export class MyComponent {
  isSubmitting = false;

  onSubmit() {
    this.isSubmitting = true;
    // Handle submission
  }
}
```

```html
<!-- component.html -->
<cre8-button
  [disabled]="isSubmitting"
  (click)="onSubmit()">
  {{ isSubmitting ? 'Submitting...' : 'Submit' }}
</cre8-button>
```

#### cre8-danger-button
Destructive action button (delete, remove, etc.).

**Tag**: `<cre8-danger-button></cre8-danger-button>`

**Usage**:
```html
<cre8-danger-button (click)="deleteItem()">Delete</cre8-danger-button>
```

#### cre8-split-button
Button with dropdown menu for multiple actions.

**Tag**: `<cre8-split-button></cre8-split-button>`

**Usage**:
```html
<cre8-split-button>
  <cre8-button slot="primary">Save</cre8-button>
  <cre8-dropdown slot="menu">
    <cre8-dropdown-item>Save and Continue</cre8-dropdown-item>
    <cre8-dropdown-item>Save as Draft</cre8-dropdown-item>
  </cre8-dropdown>
</cre8-split-button>
```

---

### Form Components

#### cre8-field
Form field wrapper with label and validation.

**Tag**: `<cre8-field></cre8-field>`

**Common Attributes**:
- `label` - Field label
- `required` - Required field indicator
- `error` - Error state (boolean)
- `disabled` - Disabled state (boolean)

**Usage**:
```html
<cre8-field label="Email Address" required>
  <input type="email" id="email" />
  <cre8-field-note>Enter a valid email address</cre8-field-note>
</cre8-field>
```

**Angular Reactive Forms Example**:
```typescript
// component.ts
import { FormBuilder, FormGroup, Validators } from '@angular/forms';

export class FormComponent {
  form: FormGroup;

  constructor(private fb: FormBuilder) {
    this.form = this.fb.group({
      email: ['', [Validators.required, Validators.email]],
      password: ['', [Validators.required, Validators.minLength(8)]]
    });
  }

  get emailError() {
    const control = this.form.get('email');
    return control?.invalid && control?.touched;
  }
}
```

```html
<!-- component.html -->
<form [formGroup]="form">
  <cre8-field
    label="Email"
    required
    [error]="emailError">
    <input type="email" formControlName="email" />
    <cre8-field-note *ngIf="emailError">
      Please enter a valid email
    </cre8-field-note>
  </cre8-field>
</form>
```

#### cre8-checkbox-field
Checkbox group container.

**Tag**: `<cre8-checkbox-field></cre8-checkbox-field>`

**Attributes**:
- `legend` - Group label

**Usage**:
```html
<cre8-checkbox-field legend="Select options">
  <cre8-checkbox-field-item name="option1" value="1">
    Option 1
  </cre8-checkbox-field-item>
  <cre8-checkbox-field-item name="option2" value="2">
    Option 2
  </cre8-checkbox-field-item>
</cre8-checkbox-field>
```

**Angular Example with ngModel**:
```typescript
// component.ts
export class FormComponent {
  preferences = {
    newsletter: false,
    updates: false,
    offers: false
  };

  onCheckboxChange(event: Event, key: string) {
    const target = event.target as HTMLInputElement;
    this.preferences[key] = target.checked;
  }
}
```

```html
<!-- component.html -->
<cre8-checkbox-field legend="Email Preferences">
  <cre8-checkbox-field-item
    [checked]="preferences.newsletter"
    (change)="onCheckboxChange($event, 'newsletter')">
    Newsletter
  </cre8-checkbox-field-item>
  <cre8-checkbox-field-item
    [checked]="preferences.updates"
    (change)="onCheckboxChange($event, 'updates')">
    Updates
  </cre8-checkbox-field-item>
</cre8-checkbox-field>
```

#### cre8-radio-field
Radio button group.

**Tag**: `<cre8-radio-field></cre8-radio-field>`

**Usage**:
```html
<cre8-radio-field legend="Select size">
  <cre8-radio-field-item name="size" value="small">Small</cre8-radio-field-item>
  <cre8-radio-field-item name="size" value="medium">Medium</cre8-radio-field-item>
  <cre8-radio-field-item name="size" value="large">Large</cre8-radio-field-item>
</cre8-radio-field>
```

#### cre8-select
Dropdown select field.

**Tag**: `<cre8-select></cre8-select>`

**Attributes**:
- `placeholder` - Placeholder text
- `multiple` - Allow multiple selections

**Usage**:
```html
<cre8-select placeholder="Choose an option">
  <option value="1">Option 1</option>
  <option value="2">Option 2</option>
  <option value="3">Option 3</option>
</cre8-select>
```

**Angular Dynamic Options**:
```typescript
// component.ts
export class SelectComponent {
  options = [
    { value: 'us', label: 'United States' },
    { value: 'ca', label: 'Canada' },
    { value: 'mx', label: 'Mexico' }
  ];

  selectedCountry = '';
}
```

```html
<!-- component.html -->
<cre8-select
  [value]="selectedCountry"
  (change)="selectedCountry = $any($event.target).value">
  <option value="">Select a country</option>
  <option *ngFor="let opt of options" [value]="opt.value">
    {{ opt.label }}
  </option>
</cre8-select>
```

#### cre8-date-picker
Date picker input field.

**Tag**: `<cre8-date-picker></cre8-date-picker>`

**Usage**:
```html
<cre8-field label="Select Date">
  <cre8-date-picker></cre8-date-picker>
</cre8-field>
```

---

### Navigation Components

#### cre8-primary-nav
Primary navigation menu.

**Tag**: `<cre8-primary-nav></cre8-primary-nav>`

**Usage**:
```html
<cre8-primary-nav>
  <cre8-primary-nav-item href="/" active>Home</cre8-primary-nav-item>
  <cre8-primary-nav-item href="/products">Products</cre8-primary-nav-item>
  <cre8-primary-nav-item href="/about">About</cre8-primary-nav-item>
</cre8-primary-nav>
```

**Angular Router Integration**:
```html
<cre8-primary-nav>
  <cre8-primary-nav-item
    [attr.active]="isActive('/home') ? true : null"
    (click)="navigate('/home')">
    Home
  </cre8-primary-nav-item>
  <cre8-primary-nav-item
    [attr.active]="isActive('/products') ? true : null"
    (click)="navigate('/products')">
    Products
  </cre8-primary-nav-item>
</cre8-primary-nav>
```

```typescript
import { Router } from '@angular/router';

export class NavComponent {
  constructor(private router: Router) {}

  navigate(path: string) {
    this.router.navigate([path]);
  }

  isActive(path: string): boolean {
    return this.router.url === path;
  }
}
```

#### cre8-breadcrumbs
Breadcrumb navigation trail.

**Tag**: `<cre8-breadcrumbs></cre8-breadcrumbs>`

**Usage**:
```html
<cre8-breadcrumbs>
  <cre8-breadcrumbs-item href="/">Home</cre8-breadcrumbs-item>
  <cre8-breadcrumbs-item href="/products">Products</cre8-breadcrumbs-item>
  <cre8-breadcrumbs-item>Current Page</cre8-breadcrumbs-item>
</cre8-breadcrumbs>
```

**Dynamic Angular Example**:
```typescript
export class BreadcrumbComponent {
  breadcrumbs = [
    { label: 'Home', url: '/' },
    { label: 'Products', url: '/products' },
    { label: 'Category', url: '/products/category' },
    { label: 'Item', url: null } // Current page
  ];
}
```

```html
<cre8-breadcrumbs>
  <cre8-breadcrumbs-item
    *ngFor="let crumb of breadcrumbs"
    [href]="crumb.url">
    {{ crumb.label }}
  </cre8-breadcrumbs-item>
</cre8-breadcrumbs>
```

#### cre8-pagination
Page navigation component.

**Tag**: `<cre8-pagination></cre8-pagination>`

**Attributes**:
- `current-page` - Current page number
- `total-pages` - Total number of pages
- `page-size` - Items per page

**Angular Example**:
```typescript
export class PaginationComponent {
  currentPage = 1;
  totalPages = 10;
  pageSize = 20;

  onPageChange(event: CustomEvent) {
    this.currentPage = event.detail.page;
    this.loadData();
  }

  loadData() {
    // Fetch data for current page
  }
}
```

```html
<cre8-pagination
  [current-page]="currentPage"
  [total-pages]="totalPages"
  (page-change)="onPageChange($event)">
</cre8-pagination>
```

---

### Feedback Components

#### cre8-alert
Alert/notification message.

**Tag**: `<cre8-alert></cre8-alert>`

**Attributes**:
- `type` - Alert type (success, warning, error, info)
- `dismissible` - Show close button

**Usage**:
```html
<cre8-alert type="success">
  Your changes have been saved successfully!
</cre8-alert>

<cre8-alert type="error" dismissible>
  An error occurred. Please try again.
</cre8-alert>
```

**Angular Service Example**:
```typescript
// alert.service.ts
import { Injectable } from '@angular/core';
import { Subject } from 'rxjs';

export interface Alert {
  type: 'success' | 'warning' | 'error' | 'info';
  message: string;
}

@Injectable({ providedIn: 'root' })
export class AlertService {
  private alertSubject = new Subject<Alert>();
  alert$ = this.alertSubject.asObservable();

  show(type: Alert['type'], message: string) {
    this.alertSubject.next({ type, message });
  }
}
```

```typescript
// component.ts
export class AppComponent {
  currentAlert: Alert | null = null;

  constructor(private alertService: AlertService) {
    this.alertService.alert$.subscribe(alert => {
      this.currentAlert = alert;
      setTimeout(() => this.currentAlert = null, 5000);
    });
  }

  closeAlert() {
    this.currentAlert = null;
  }
}
```

```html
<!-- component.html -->
<cre8-alert
  *ngIf="currentAlert"
  [type]="currentAlert.type"
  dismissible
  (close)="closeAlert()">
  {{ currentAlert.message }}
</cre8-alert>
```

#### cre8-modal
Modal dialog component.

**Tag**: `<cre8-modal></cre8-modal>`

**Attributes**:
- `open` - Control modal visibility
- `size` - Modal size (small, medium, large)

**Usage**:
```html
<cre8-modal [open]="isOpen" (close)="closeModal()">
  <h2 slot="header">Confirm Action</h2>
  <p>Are you sure you want to proceed?</p>
  <div slot="footer">
    <cre8-button (click)="confirm()">Confirm</cre8-button>
    <cre8-button variant="secondary" (click)="closeModal()">Cancel</cre8-button>
  </div>
</cre8-modal>
```

**Angular Service for Modals**:
```typescript
// modal.service.ts
import { Injectable } from '@angular/core';
import { Subject } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class ModalService {
  private modalState = new Subject<boolean>();
  modalState$ = this.modalState.asObservable();

  open() {
    this.modalState.next(true);
  }

  close() {
    this.modalState.next(false);
  }
}
```

#### cre8-tooltip
Tooltip component for contextual help.

**Tag**: `<cre8-tooltip></cre8-tooltip>`

**Attributes**:
- `content` - Tooltip text
- `placement` - Position (top, bottom, left, right)

**Usage**:
```html
<cre8-tooltip content="Click to edit" placement="top">
  <cre8-button>Edit</cre8-button>
</cre8-tooltip>
```

---

### Data Display Components

#### cre8-table
Table component for data display.

**Tag**: `<cre8-table></cre8-table>`

**Full Example**:
```html
<cre8-table>
  <cre8-table-header>
    <cre8-table-row>
      <cre8-table-header-cell>ID</cre8-table-header-cell>
      <cre8-table-header-cell>Name</cre8-table-header-cell>
      <cre8-table-header-cell>Email</cre8-table-header-cell>
      <cre8-table-header-cell>Actions</cre8-table-header-cell>
    </cre8-table-row>
  </cre8-table-header>
  <cre8-table-body>
    <cre8-table-row>
      <cre8-table-cell>1</cre8-table-cell>
      <cre8-table-cell>John Doe</cre8-table-cell>
      <cre8-table-cell>john@example.com</cre8-table-cell>
      <cre8-table-cell>
        <cre8-button size="small">Edit</cre8-button>
      </cre8-table-cell>
    </cre8-table-row>
  </cre8-table-body>
</cre8-table>
```

**Angular Dynamic Table**:
```typescript
export class TableComponent {
  users = [
    { id: 1, name: 'John Doe', email: 'john@example.com' },
    { id: 2, name: 'Jane Smith', email: 'jane@example.com' },
    { id: 3, name: 'Bob Johnson', email: 'bob@example.com' }
  ];

  editUser(user: any) {
    console.log('Edit user:', user);
  }

  deleteUser(user: any) {
    this.users = this.users.filter(u => u.id !== user.id);
  }
}
```

```html
<cre8-table>
  <cre8-table-header>
    <cre8-table-row>
      <cre8-table-header-cell>ID</cre8-table-header-cell>
      <cre8-table-header-cell>Name</cre8-table-header-cell>
      <cre8-table-header-cell>Email</cre8-table-header-cell>
      <cre8-table-header-cell>Actions</cre8-table-header-cell>
    </cre8-table-row>
  </cre8-table-header>
  <cre8-table-body>
    <cre8-table-row *ngFor="let user of users">
      <cre8-table-cell>{{ user.id }}</cre8-table-cell>
      <cre8-table-cell>{{ user.name }}</cre8-table-cell>
      <cre8-table-cell>{{ user.email }}</cre8-table-cell>
      <cre8-table-cell>
        <cre8-button size="small" (click)="editUser(user)">Edit</cre8-button>
        <cre8-danger-button size="small" (click)="deleteUser(user)">
          Delete
        </cre8-danger-button>
      </cre8-table-cell>
    </cre8-table-row>
  </cre8-table-body>
</cre8-table>
```

#### cre8-chart
Chart visualization component.

**Tag**: `<cre8-chart></cre8-chart>`

**Attributes**:
- `type` - Chart type (line, bar, pie, etc.)
- `data` - Chart data (JSON)

**Angular Chart Example**:
```typescript
export class ChartComponent {
  chartData = {
    labels: ['January', 'February', 'March', 'April', 'May'],
    datasets: [{
      label: 'Sales',
      data: [65, 59, 80, 81, 56],
      backgroundColor: 'rgba(75, 192, 192, 0.2)',
      borderColor: 'rgba(75, 192, 192, 1)'
    }]
  };
}
```

```html
<cre8-chart
  type="line"
  [data]="chartData">
</cre8-chart>
```

#### cre8-progress-meter
Progress indicator.

**Tag**: `<cre8-progress-meter></cre8-progress-meter>`

**Attributes**:
- `value` - Current value (0-100)
- `max` - Maximum value

**Usage**:
```html
<cre8-progress-meter value="75" max="100"></cre8-progress-meter>
```

**Angular Example**:
```typescript
export class ProgressComponent {
  progress = 0;

  startProcess() {
    const interval = setInterval(() => {
      this.progress += 10;
      if (this.progress >= 100) {
        clearInterval(interval);
      }
    }, 500);
  }
}
```

```html
<cre8-progress-meter [value]="progress" max="100"></cre8-progress-meter>
<cre8-button (click)="startProcess()">Start</cre8-button>
```

---

### Content Components

#### cre8-tabs
Tab navigation container.

**Tag**: `<cre8-tabs></cre8-tabs>`

**Usage**:
```html
<cre8-tabs>
  <cre8-tab slot="tab" panel="tab1">Tab 1</cre8-tab>
  <cre8-tab slot="tab" panel="tab2">Tab 2</cre8-tab>

  <cre8-tab-panel id="tab1">
    Content for tab 1
  </cre8-tab-panel>
  <cre8-tab-panel id="tab2">
    Content for tab 2
  </cre8-tab-panel>
</cre8-tabs>
```

**Angular Dynamic Tabs**:
```typescript
export class TabsComponent {
  tabs = [
    { id: 'profile', label: 'Profile', content: 'Profile content...' },
    { id: 'settings', label: 'Settings', content: 'Settings content...' },
    { id: 'history', label: 'History', content: 'History content...' }
  ];
}
```

```html
<cre8-tabs>
  <cre8-tab
    *ngFor="let tab of tabs"
    slot="tab"
    [panel]="tab.id">
    {{ tab.label }}
  </cre8-tab>

  <cre8-tab-panel
    *ngFor="let tab of tabs"
    [id]="tab.id">
    {{ tab.content }}
  </cre8-tab-panel>
</cre8-tabs>
```

#### cre8-accordion
Collapsible content sections.

**Tag**: `<cre8-accordion></cre8-accordion>`

**Usage**:
```html
<cre8-accordion>
  <cre8-accordion-item summary="Section 1">
    Content for section 1
  </cre8-accordion-item>
  <cre8-accordion-item summary="Section 2" open>
    Content for section 2 (initially open)
  </cre8-accordion-item>
</cre8-accordion>
```

#### cre8-card
Card container component.

**Tag**: `<cre8-card></cre8-card>`

**Usage**:
```html
<cre8-card>
  <h3 slot="header">Card Title</h3>
  <p>This is the card body content.</p>
  <div slot="footer">
    <cre8-button>Action</cre8-button>
  </div>
</cre8-card>
```

**Angular Card Grid**:
```typescript
export class CardGridComponent {
  cards = [
    { title: 'Card 1', content: 'Description 1', action: 'Learn More' },
    { title: 'Card 2', content: 'Description 2', action: 'View Details' },
    { title: 'Card 3', content: 'Description 3', action: 'Get Started' }
  ];

  handleAction(card: any) {
    console.log('Action clicked:', card.title);
  }
}
```

```html
<cre8-grid columns="3" gap="medium">
  <cre8-grid-item *ngFor="let card of cards">
    <cre8-card>
      <h3 slot="header">{{ card.title }}</h3>
      <p>{{ card.content }}</p>
      <div slot="footer">
        <cre8-button (click)="handleAction(card)">
          {{ card.action }}
        </cre8-button>
      </div>
    </cre8-card>
  </cre8-grid-item>
</cre8-grid>
```

---

### UI Components

#### cre8-badge
Small status or count indicator.

**Tag**: `<cre8-badge></cre8-badge>`

**Attributes**:
- `variant` - Badge style (primary, success, warning, error)

**Usage**:
```html
<cre8-badge variant="success">New</cre8-badge>
<cre8-badge variant="error">3</cre8-badge>
```

#### cre8-tag
Tag component for labels.

**Tag**: `<cre8-tag></cre8-tag>`

**Usage**:
```html
<cre8-tag-list>
  <cre8-tag>JavaScript</cre8-tag>
  <cre8-tag>TypeScript</cre8-tag>
  <cre8-tag>Angular</cre8-tag>
</cre8-tag-list>
```

**Angular Dynamic Tags**:
```typescript
export class TagComponent {
  tags = ['JavaScript', 'TypeScript', 'Angular', 'Web Components'];

  removeTag(tag: string) {
    this.tags = this.tags.filter(t => t !== tag);
  }
}
```

```html
<cre8-tag-list>
  <cre8-remove-tag
    *ngFor="let tag of tags"
    (remove)="removeTag(tag)">
    {{ tag }}
  </cre8-remove-tag>
</cre8-tag-list>
```

#### cre8-icon
Icon component.

**Tag**: `<cre8-icon></cre8-icon>`

**Attributes**:
- `name` - Icon name
- `size` - Icon size

**Usage**:
```html
<cre8-icon name="home" size="24"></cre8-icon>
<cre8-icon name="user" size="32"></cre8-icon>
```

#### cre8-loading-spinner
Loading indicator.

**Tag**: `<cre8-loading-spinner></cre8-loading-spinner>`

**Usage**:
```html
<cre8-loading-spinner *ngIf="isLoading"></cre8-loading-spinner>
```

#### cre8-skeleton-loader
Skeleton placeholder for loading content.

**Tag**: `<cre8-skeleton-loader></cre8-skeleton-loader>`

**Usage**:
```html
<div *ngIf="!dataLoaded">
  <cre8-skeleton-loader></cre8-skeleton-loader>
</div>
<div *ngIf="dataLoaded">
  <!-- Actual content -->
</div>
```

---

## Complete Component Index

| Component | Category | Description |
|-----------|----------|-------------|
| cre8-accordion | Content | Collapsible content container |
| cre8-accordion-item | Content | Individual accordion section |
| cre8-alert | Feedback | Alert/notification message |
| cre8-badge | UI | Status or count indicator |
| cre8-band | Layout | Content band/section |
| cre8-breadcrumbs | Navigation | Breadcrumb trail |
| cre8-breadcrumbs-item | Navigation | Breadcrumb item |
| cre8-button | Button | Primary action button |
| cre8-button-group | Button | Button group container |
| cre8-card | Content | Card container |
| cre8-chart | Data Display | Chart visualization |
| cre8-checkbox-field | Form | Checkbox group |
| cre8-checkbox-field-item | Form | Individual checkbox |
| cre8-danger-button | Button | Destructive action button |
| cre8-date-picker | Form | Date picker input |
| cre8-divider | UI | Visual divider |
| cre8-dropdown | Menu | Dropdown menu |
| cre8-dropdown-item | Menu | Dropdown item |
| cre8-feature | Layout | Feature section |
| cre8-field | Form | Form field wrapper |
| cre8-field-note | Form | Field helper text |
| cre8-footer | Layout | Page footer |
| cre8-global-nav | Navigation | Global navigation |
| cre8-global-nav-item | Navigation | Global nav item |
| cre8-grid | Layout | Grid system |
| cre8-grid-item | Layout | Grid item |
| cre8-header | Layout | Page header |
| cre8-heading | Content | Heading component |
| cre8-hero | Layout | Hero section |
| cre8-icon | UI | Icon component |
| cre8-inline-alert | Feedback | Inline alert |
| cre8-layout | Layout | Main layout wrapper |
| cre8-layout-container | Layout | Layout container |
| cre8-layout-section | Layout | Layout section |
| cre8-linelength-container | Layout | Line length container |
| cre8-link | Content | Link component |
| cre8-link-list | Content | Link list |
| cre8-link-list-item | Content | Link list item |
| cre8-list | Content | List container |
| cre8-list-item | Content | List item |
| cre8-loading-spinner | UI | Loading indicator |
| cre8-logo | UI | Logo component |
| cre8-main | Layout | Main content area |
| cre8-modal | Feedback | Modal dialog |
| cre8-multi-select | Form | Multi-select dropdown |
| cre8-nav-container | Navigation | Nav container |
| cre8-page-header | Layout | Page header section |
| cre8-pagination | Navigation | Page navigation |
| cre8-percent-bar | Data Display | Percent bar |
| cre8-popover | Feedback | Popover component |
| cre8-primary-nav | Navigation | Primary navigation |
| cre8-primary-nav-item | Navigation | Primary nav item |
| cre8-progress-meter | Data Display | Progress meter |
| cre8-progress-steps | Data Display | Progress steps |
| cre8-progress-steps-item | Data Display | Progress step item |
| cre8-radio-field | Form | Radio button group |
| cre8-radio-field-item | Form | Individual radio button |
| cre8-remove-tag | UI | Removable tag |
| cre8-section | Layout | Content section |
| cre8-select | Form | Select dropdown |
| cre8-select-tile | Form | Selectable tile |
| cre8-select-tile-list | Form | Selectable tile list |
| cre8-skeleton-loader | UI | Skeleton placeholder |
| cre8-split-button | Button | Split button with menu |
| cre8-submenu | Menu | Submenu |
| cre8-submenu-item | Menu | Submenu item |
| cre8-tab | Content | Individual tab |
| cre8-tab-panel | Content | Tab panel content |
| cre8-table | Data Display | Table component |
| cre8-table-body | Data Display | Table body |
| cre8-table-cell | Data Display | Table cell |
| cre8-table-header | Data Display | Table header |
| cre8-table-header-cell | Data Display | Table header cell |
| cre8-table-object | Data Display | Table object |
| cre8-table-row | Data Display | Table row |
| cre8-tabs | Content | Tabs container |
| cre8-tag | UI | Tag label |
| cre8-tag-list | UI | Tag list container |
| cre8-tertiary-nav | Navigation | Tertiary navigation |
| cre8-tertiary-nav-item | Navigation | Tertiary nav item |
| cre8-text-link | Content | Text link |
| cre8-text-passage | Content | Text passage |
| cre8-tooltip | Feedback | Tooltip |
| cre8-utility-nav | Navigation | Utility navigation |
| cre8-utility-nav-item | Navigation | Utility nav item |

---

For more usage examples and advanced patterns, see the [Advanced Usage Guide](./ADVANCED-USAGE.md).
