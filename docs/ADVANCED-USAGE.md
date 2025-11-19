# Advanced Usage Guide - cre8 Web Components in Angular

This guide covers advanced patterns and real-world examples for using @cre8_dev/cre8-wc in Angular applications.

---

## Table of Contents

1. [Building a Complete Form](#building-a-complete-form)
2. [Creating a Dashboard](#creating-a-dashboard)
3. [Data Tables with Sorting and Filtering](#data-tables-with-sorting-and-filtering)
4. [Navigation with Angular Router](#navigation-with-angular-router)
5. [Form Validation Patterns](#form-validation-patterns)
6. [Theming and Customization](#theming-and-customization)
7. [Performance Optimization](#performance-optimization)
8. [Accessibility Best Practices](#accessibility-best-practices)

---

## Building a Complete Form

### Registration Form Example

```typescript
// registration-form.component.ts
import { Component, CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';
import { FormBuilder, FormGroup, Validators, ReactiveFormsModule } from '@angular/forms';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-registration-form',
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule],
  schemas: [CUSTOM_ELEMENTS_SCHEMA],
  templateUrl: './registration-form.component.html',
  styleUrls: ['./registration-form.component.css']
})
export class RegistrationFormComponent {
  registrationForm: FormGroup;
  isSubmitting = false;
  showSuccessAlert = false;

  countries = [
    { value: 'us', label: 'United States' },
    { value: 'ca', label: 'Canada' },
    { value: 'uk', label: 'United Kingdom' }
  ];

  constructor(private fb: FormBuilder) {
    this.registrationForm = this.fb.group({
      firstName: ['', [Validators.required, Validators.minLength(2)]],
      lastName: ['', [Validators.required, Validators.minLength(2)]],
      email: ['', [Validators.required, Validators.email]],
      password: ['', [Validators.required, Validators.minLength(8)]],
      country: ['', Validators.required],
      agreeToTerms: [false, Validators.requiredTrue],
      newsletter: [false]
    });
  }

  get firstName() { return this.registrationForm.get('firstName'); }
  get lastName() { return this.registrationForm.get('lastName'); }
  get email() { return this.registrationForm.get('email'); }
  get password() { return this.registrationForm.get('password'); }
  get country() { return this.registrationForm.get('country'); }

  getFieldError(fieldName: string): boolean {
    const field = this.registrationForm.get(fieldName);
    return !!(field?.invalid && field?.touched);
  }

  getErrorMessage(fieldName: string): string {
    const field = this.registrationForm.get(fieldName);
    if (field?.hasError('required')) return 'This field is required';
    if (field?.hasError('email')) return 'Please enter a valid email';
    if (field?.hasError('minlength')) {
      const minLength = field.errors?.['minlength'].requiredLength;
      return `Must be at least ${minLength} characters`;
    }
    return '';
  }

  onSubmit() {
    if (this.registrationForm.invalid) {
      Object.keys(this.registrationForm.controls).forEach(key => {
        this.registrationForm.get(key)?.markAsTouched();
      });
      return;
    }

    this.isSubmitting = true;

    // Simulate API call
    setTimeout(() => {
      console.log('Form submitted:', this.registrationForm.value);
      this.isSubmitting = false;
      this.showSuccessAlert = true;
      this.registrationForm.reset();

      setTimeout(() => this.showSuccessAlert = false, 5000);
    }, 2000);
  }

  onCheckboxChange(event: Event, controlName: string) {
    const target = event.target as HTMLInputElement;
    this.registrationForm.get(controlName)?.setValue(target.checked);
  }

  onSelectChange(event: Event) {
    const target = event.target as HTMLSelectElement;
    this.country?.setValue(target.value);
  }
}
```

```html
<!-- registration-form.component.html -->
<cre8-layout>
  <cre8-main>
    <cre8-linelength-container>
      <cre8-heading level="1">Create Account</cre8-heading>

      <cre8-alert
        *ngIf="showSuccessAlert"
        type="success"
        dismissible
        (close)="showSuccessAlert = false">
        Registration successful! Welcome aboard.
      </cre8-alert>

      <form [formGroup]="registrationForm" (ngSubmit)="onSubmit()">
        <cre8-grid columns="2" gap="medium">
          <!-- First Name -->
          <cre8-grid-item>
            <cre8-field
              label="First Name"
              required
              [error]="getFieldError('firstName')">
              <input
                type="text"
                formControlName="firstName"
                placeholder="Enter your first name" />
              <cre8-field-note *ngIf="getFieldError('firstName')">
                {{ getErrorMessage('firstName') }}
              </cre8-field-note>
            </cre8-field>
          </cre8-grid-item>

          <!-- Last Name -->
          <cre8-grid-item>
            <cre8-field
              label="Last Name"
              required
              [error]="getFieldError('lastName')">
              <input
                type="text"
                formControlName="lastName"
                placeholder="Enter your last name" />
              <cre8-field-note *ngIf="getFieldError('lastName')">
                {{ getErrorMessage('lastName') }}
              </cre8-field-note>
            </cre8-field>
          </cre8-grid-item>
        </cre8-grid>

        <!-- Email -->
        <cre8-field
          label="Email Address"
          required
          [error]="getFieldError('email')">
          <input
            type="email"
            formControlName="email"
            placeholder="you@example.com" />
          <cre8-field-note *ngIf="getFieldError('email')">
            {{ getErrorMessage('email') }}
          </cre8-field-note>
        </cre8-field>

        <!-- Password -->
        <cre8-field
          label="Password"
          required
          [error]="getFieldError('password')">
          <input
            type="password"
            formControlName="password"
            placeholder="At least 8 characters" />
          <cre8-field-note *ngIf="getFieldError('password')">
            {{ getErrorMessage('password') }}
          </cre8-field-note>
        </cre8-field>

        <!-- Country -->
        <cre8-field
          label="Country"
          required
          [error]="getFieldError('country')">
          <cre8-select
            [value]="country?.value"
            (change)="onSelectChange($event)">
            <option value="">Select a country</option>
            <option *ngFor="let c of countries" [value]="c.value">
              {{ c.label }}
            </option>
          </cre8-select>
          <cre8-field-note *ngIf="getFieldError('country')">
            Please select a country
          </cre8-field-note>
        </cre8-field>

        <!-- Checkboxes -->
        <cre8-checkbox-field>
          <cre8-checkbox-field-item
            name="agreeToTerms"
            [checked]="registrationForm.get('agreeToTerms')?.value"
            (change)="onCheckboxChange($event, 'agreeToTerms')">
            I agree to the Terms and Conditions *
          </cre8-checkbox-field-item>
          <cre8-checkbox-field-item
            name="newsletter"
            [checked]="registrationForm.get('newsletter')?.value"
            (change)="onCheckboxChange($event, 'newsletter')">
            Subscribe to newsletter
          </cre8-checkbox-field-item>
        </cre8-checkbox-field>

        <!-- Submit Button -->
        <cre8-button
          type="submit"
          [disabled]="isSubmitting">
          {{ isSubmitting ? 'Submitting...' : 'Create Account' }}
        </cre8-button>
      </form>
    </cre8-linelength-container>
  </cre8-main>
</cre8-layout>
```

---

## Creating a Dashboard

### Dashboard with Cards and Charts

```typescript
// dashboard.component.ts
import { Component, OnInit, CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';
import { CommonModule } from '@angular/common';

interface DashboardCard {
  title: string;
  value: string | number;
  change: number;
  icon: string;
}

@Component({
  selector: 'app-dashboard',
  standalone: true,
  imports: [CommonModule],
  schemas: [CUSTOM_ELEMENTS_SCHEMA],
  templateUrl: './dashboard.component.html'
})
export class DashboardComponent implements OnInit {
  isLoading = true;

  stats: DashboardCard[] = [
    { title: 'Total Users', value: '12,345', change: 12.5, icon: 'users' },
    { title: 'Revenue', value: '$54,321', change: -3.2, icon: 'dollar' },
    { title: 'Active Sessions', value: '842', change: 8.1, icon: 'activity' },
    { title: 'Conversion Rate', value: '3.24%', change: 0.5, icon: 'trending-up' }
  ];

  chartData = {
    labels: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun'],
    datasets: [{
      label: 'Monthly Revenue',
      data: [12000, 19000, 15000, 25000, 22000, 30000],
      backgroundColor: 'rgba(54, 162, 235, 0.2)',
      borderColor: 'rgba(54, 162, 235, 1)',
      borderWidth: 2
    }]
  };

  recentActivities = [
    { user: 'John Doe', action: 'created a new account', time: '2 minutes ago' },
    { user: 'Jane Smith', action: 'completed purchase', time: '15 minutes ago' },
    { user: 'Bob Johnson', action: 'updated profile', time: '1 hour ago' }
  ];

  ngOnInit() {
    // Simulate loading data
    setTimeout(() => {
      this.isLoading = false;
    }, 1500);
  }

  getChangeColor(change: number): string {
    return change >= 0 ? 'success' : 'error';
  }

  getChangeIcon(change: number): string {
    return change >= 0 ? '↑' : '↓';
  }
}
```

```html
<!-- dashboard.component.html -->
<cre8-layout>
  <cre8-header>
    <cre8-page-header>
      <cre8-heading level="1">Dashboard</cre8-heading>
      <p>Welcome back! Here's what's happening.</p>
    </cre8-page-header>
  </cre8-header>

  <cre8-main>
    <!-- Loading State -->
    <div *ngIf="isLoading">
      <cre8-grid columns="4" gap="medium">
        <cre8-grid-item *ngFor="let i of [1,2,3,4]">
          <cre8-skeleton-loader></cre8-skeleton-loader>
        </cre8-grid-item>
      </cre8-grid>
    </div>

    <!-- Stats Cards -->
    <cre8-grid columns="4" gap="medium" *ngIf="!isLoading">
      <cre8-grid-item *ngFor="let stat of stats">
        <cre8-card>
          <div style="display: flex; justify-content: space-between; align-items: start;">
            <div>
              <h3>{{ stat.title }}</h3>
              <p style="font-size: 2rem; font-weight: bold; margin: 0.5rem 0;">
                {{ stat.value }}
              </p>
              <cre8-badge [variant]="getChangeColor(stat.change)">
                {{ getChangeIcon(stat.change) }} {{ Math.abs(stat.change) }}%
              </cre8-badge>
            </div>
            <cre8-icon [name]="stat.icon" size="32"></cre8-icon>
          </div>
        </cre8-card>
      </cre8-grid-item>
    </cre8-grid>

    <!-- Chart and Activity -->
    <cre8-grid columns="2" gap="large" style="margin-top: 2rem;">
      <!-- Chart -->
      <cre8-grid-item>
        <cre8-card>
          <h3 slot="header">Revenue Trend</h3>
          <cre8-chart
            type="line"
            [data]="chartData">
          </cre8-chart>
        </cre8-card>
      </cre8-grid-item>

      <!-- Recent Activity -->
      <cre8-grid-item>
        <cre8-card>
          <h3 slot="header">Recent Activity</h3>
          <cre8-list>
            <cre8-list-item *ngFor="let activity of recentActivities">
              <strong>{{ activity.user }}</strong> {{ activity.action }}
              <br>
              <small style="color: #666;">{{ activity.time }}</small>
            </cre8-list-item>
          </cre8-list>
        </cre8-card>
      </cre8-grid-item>
    </cre8-grid>
  </cre8-main>
</cre8-layout>
```

---

## Data Tables with Sorting and Filtering

```typescript
// users-table.component.ts
import { Component, CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';
import { CommonModule } from '@angular/common';

interface User {
  id: number;
  name: string;
  email: string;
  role: string;
  status: 'active' | 'inactive';
  joinDate: string;
}

@Component({
  selector: 'app-users-table',
  standalone: true,
  imports: [CommonModule],
  schemas: [CUSTOM_ELEMENTS_SCHEMA],
  templateUrl: './users-table.component.html'
})
export class UsersTableComponent {
  users: User[] = [
    { id: 1, name: 'John Doe', email: 'john@example.com', role: 'Admin', status: 'active', joinDate: '2023-01-15' },
    { id: 2, name: 'Jane Smith', email: 'jane@example.com', role: 'User', status: 'active', joinDate: '2023-02-20' },
    { id: 3, name: 'Bob Johnson', email: 'bob@example.com', role: 'User', status: 'inactive', joinDate: '2023-03-10' },
    { id: 4, name: 'Alice Williams', email: 'alice@example.com', role: 'Manager', status: 'active', joinDate: '2023-01-05' },
    { id: 5, name: 'Charlie Brown', email: 'charlie@example.com', role: 'User', status: 'active', joinDate: '2023-04-12' }
  ];

  filteredUsers: User[] = [...this.users];
  searchTerm = '';
  selectedRole = '';
  sortColumn: keyof User = 'name';
  sortDirection: 'asc' | 'desc' = 'asc';

  // Pagination
  currentPage = 1;
  pageSize = 10;
  totalPages = 1;

  // Modal
  showDeleteModal = false;
  userToDelete: User | null = null;

  ngOnInit() {
    this.applyFilters();
  }

  onSearch(event: Event) {
    const target = event.target as HTMLInputElement;
    this.searchTerm = target.value.toLowerCase();
    this.applyFilters();
  }

  onRoleFilter(event: Event) {
    const target = event.target as HTMLSelectElement;
    this.selectedRole = target.value;
    this.applyFilters();
  }

  applyFilters() {
    this.filteredUsers = this.users.filter(user => {
      const matchesSearch = user.name.toLowerCase().includes(this.searchTerm) ||
                           user.email.toLowerCase().includes(this.searchTerm);
      const matchesRole = !this.selectedRole || user.role === this.selectedRole;
      return matchesSearch && matchesRole;
    });

    this.sortUsers();
    this.updatePagination();
  }

  sortBy(column: keyof User) {
    if (this.sortColumn === column) {
      this.sortDirection = this.sortDirection === 'asc' ? 'desc' : 'asc';
    } else {
      this.sortColumn = column;
      this.sortDirection = 'asc';
    }
    this.sortUsers();
  }

  sortUsers() {
    this.filteredUsers.sort((a, b) => {
      const aVal = a[this.sortColumn];
      const bVal = b[this.sortColumn];

      if (aVal < bVal) return this.sortDirection === 'asc' ? -1 : 1;
      if (aVal > bVal) return this.sortDirection === 'asc' ? 1 : -1;
      return 0;
    });
  }

  updatePagination() {
    this.totalPages = Math.ceil(this.filteredUsers.length / this.pageSize);
    if (this.currentPage > this.totalPages) {
      this.currentPage = 1;
    }
  }

  get paginatedUsers() {
    const start = (this.currentPage - 1) * this.pageSize;
    const end = start + this.pageSize;
    return this.filteredUsers.slice(start, end);
  }

  editUser(user: User) {
    console.log('Edit user:', user);
    // Implement edit logic
  }

  confirmDelete(user: User) {
    this.userToDelete = user;
    this.showDeleteModal = true;
  }

  deleteUser() {
    if (this.userToDelete) {
      this.users = this.users.filter(u => u.id !== this.userToDelete!.id);
      this.applyFilters();
      this.closeDeleteModal();
    }
  }

  closeDeleteModal() {
    this.showDeleteModal = false;
    this.userToDelete = null;
  }

  getStatusBadgeVariant(status: string): string {
    return status === 'active' ? 'success' : 'error';
  }
}
```

```html
<!-- users-table.component.html -->
<cre8-layout>
  <cre8-main>
    <cre8-page-header>
      <cre8-heading level="1">User Management</cre8-heading>
    </cre8-page-header>

    <!-- Filters -->
    <cre8-card>
      <cre8-grid columns="3" gap="medium">
        <cre8-grid-item>
          <cre8-field label="Search">
            <input
              type="text"
              placeholder="Search by name or email..."
              (input)="onSearch($event)" />
          </cre8-field>
        </cre8-grid-item>

        <cre8-grid-item>
          <cre8-field label="Filter by Role">
            <cre8-select (change)="onRoleFilter($event)">
              <option value="">All Roles</option>
              <option value="Admin">Admin</option>
              <option value="Manager">Manager</option>
              <option value="User">User</option>
            </cre8-select>
          </cre8-field>
        </cre8-grid-item>

        <cre8-grid-item style="display: flex; align-items: flex-end;">
          <cre8-button>Add New User</cre8-button>
        </cre8-grid-item>
      </cre8-grid>
    </cre8-card>

    <!-- Table -->
    <cre8-card style="margin-top: 1.5rem;">
      <cre8-table>
        <cre8-table-header>
          <cre8-table-row>
            <cre8-table-header-cell (click)="sortBy('id')">
              ID {{ sortColumn === 'id' ? (sortDirection === 'asc' ? '↑' : '↓') : '' }}
            </cre8-table-header-cell>
            <cre8-table-header-cell (click)="sortBy('name')">
              Name {{ sortColumn === 'name' ? (sortDirection === 'asc' ? '↑' : '↓') : '' }}
            </cre8-table-header-cell>
            <cre8-table-header-cell (click)="sortBy('email')">
              Email {{ sortColumn === 'email' ? (sortDirection === 'asc' ? '↑' : '↓') : '' }}
            </cre8-table-header-cell>
            <cre8-table-header-cell>Role</cre8-table-header-cell>
            <cre8-table-header-cell>Status</cre8-table-header-cell>
            <cre8-table-header-cell>Join Date</cre8-table-header-cell>
            <cre8-table-header-cell>Actions</cre8-table-header-cell>
          </cre8-table-row>
        </cre8-table-header>
        <cre8-table-body>
          <cre8-table-row *ngFor="let user of paginatedUsers">
            <cre8-table-cell>{{ user.id }}</cre8-table-cell>
            <cre8-table-cell>{{ user.name }}</cre8-table-cell>
            <cre8-table-cell>{{ user.email }}</cre8-table-cell>
            <cre8-table-cell>{{ user.role }}</cre8-table-cell>
            <cre8-table-cell>
              <cre8-badge [variant]="getStatusBadgeVariant(user.status)">
                {{ user.status }}
              </cre8-badge>
            </cre8-table-cell>
            <cre8-table-cell>{{ user.joinDate }}</cre8-table-cell>
            <cre8-table-cell>
              <cre8-button-group>
                <cre8-button size="small" (click)="editUser(user)">
                  Edit
                </cre8-button>
                <cre8-danger-button size="small" (click)="confirmDelete(user)">
                  Delete
                </cre8-danger-button>
              </cre8-button-group>
            </cre8-table-cell>
          </cre8-table-row>
        </cre8-table-body>
      </cre8-table>

      <!-- Pagination -->
      <div slot="footer">
        <cre8-pagination
          [current-page]="currentPage"
          [total-pages]="totalPages"
          (page-change)="currentPage = $event.detail.page">
        </cre8-pagination>
      </div>
    </cre8-card>

    <!-- Delete Confirmation Modal -->
    <cre8-modal
      [open]="showDeleteModal"
      (close)="closeDeleteModal()">
      <h2 slot="header">Confirm Deletion</h2>
      <p>Are you sure you want to delete user <strong>{{ userToDelete?.name }}</strong>?</p>
      <p>This action cannot be undone.</p>
      <div slot="footer">
        <cre8-button-group>
          <cre8-danger-button (click)="deleteUser()">Delete</cre8-danger-button>
          <cre8-button variant="secondary" (click)="closeDeleteModal()">
            Cancel
          </cre8-button>
        </cre8-button-group>
      </div>
    </cre8-modal>
  </cre8-main>
</cre8-layout>
```

---

## Navigation with Angular Router

```typescript
// app-navigation.component.ts
import { Component, CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';
import { Router, NavigationEnd } from '@angular/router';
import { CommonModule } from '@angular/common';
import { filter } from 'rxjs/operators';

@Component({
  selector: 'app-navigation',
  standalone: true,
  imports: [CommonModule],
  schemas: [CUSTOM_ELEMENTS_SCHEMA],
  templateUrl: './app-navigation.component.html'
})
export class AppNavigationComponent {
  currentRoute = '';

  navItems = [
    { label: 'Dashboard', path: '/dashboard', icon: 'home' },
    { label: 'Users', path: '/users', icon: 'users' },
    { label: 'Products', path: '/products', icon: 'package' },
    { label: 'Analytics', path: '/analytics', icon: 'chart' },
    { label: 'Settings', path: '/settings', icon: 'settings' }
  ];

  constructor(private router: Router) {
    this.currentRoute = this.router.url;

    this.router.events
      .pipe(filter(event => event instanceof NavigationEnd))
      .subscribe((event: any) => {
        this.currentRoute = event.url;
      });
  }

  navigate(path: string) {
    this.router.navigate([path]);
  }

  isActive(path: string): boolean {
    return this.currentRoute === path;
  }
}
```

```html
<!-- app-navigation.component.html -->
<cre8-header>
  <cre8-global-nav>
    <cre8-logo slot="logo">MyApp</cre8-logo>

    <cre8-primary-nav>
      <cre8-primary-nav-item
        *ngFor="let item of navItems"
        [attr.active]="isActive(item.path) ? true : null"
        (click)="navigate(item.path)">
        <cre8-icon [name]="item.icon" size="20"></cre8-icon>
        {{ item.label }}
      </cre8-primary-nav-item>
    </cre8-primary-nav>

    <cre8-utility-nav>
      <cre8-utility-nav-item>
        <cre8-button variant="secondary">Notifications</cre8-button>
      </cre8-utility-nav-item>
      <cre8-utility-nav-item>
        <cre8-dropdown>
          <cre8-button slot="trigger">Profile</cre8-button>
          <cre8-dropdown-item (click)="navigate('/profile')">
            My Profile
          </cre8-dropdown-item>
          <cre8-dropdown-item (click)="navigate('/settings')">
            Settings
          </cre8-dropdown-item>
          <cre8-divider></cre8-divider>
          <cre8-dropdown-item (click)="logout()">
            Logout
          </cre8-dropdown-item>
        </cre8-dropdown>
      </cre8-utility-nav-item>
    </cre8-utility-nav>
  </cre8-global-nav>
</cre8-header>
```

---

## Theming and Customization

### Custom CSS Variables

```css
/* global-styles.css */
:root {
  /* Primary Colors */
  --cre8-primary-color: #007bff;
  --cre8-primary-hover: #0056b3;
  --cre8-primary-active: #004085;

  /* Secondary Colors */
  --cre8-secondary-color: #6c757d;
  --cre8-success-color: #28a745;
  --cre8-warning-color: #ffc107;
  --cre8-danger-color: #dc3545;
  --cre8-info-color: #17a2b8;

  /* Typography */
  --cre8-font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  --cre8-font-size-base: 16px;
  --cre8-line-height: 1.5;

  /* Spacing */
  --cre8-spacing-xs: 0.25rem;
  --cre8-spacing-sm: 0.5rem;
  --cre8-spacing-md: 1rem;
  --cre8-spacing-lg: 1.5rem;
  --cre8-spacing-xl: 2rem;

  /* Border Radius */
  --cre8-border-radius: 4px;
  --cre8-border-radius-lg: 8px;

  /* Shadows */
  --cre8-shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --cre8-shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
  --cre8-shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);
}

/* Dark Theme */
[data-theme="dark"] {
  --cre8-bg-color: #1a1a1a;
  --cre8-text-color: #ffffff;
  --cre8-border-color: #333333;
}
```

---

## Performance Optimization

### Lazy Loading Components

```typescript
// feature.module.ts
import { NgModule, CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RouterModule, Routes } from '@angular/router';

const routes: Routes = [
  {
    path: '',
    loadComponent: () => import('./feature.component').then(m => m.FeatureComponent)
  }
];

@NgModule({
  imports: [
    CommonModule,
    RouterModule.forChild(routes)
  ],
  schemas: [CUSTOM_ELEMENTS_SCHEMA]
})
export class FeatureModule {
  constructor() {
    // Lazy load only the components needed for this feature
    import('@cre8_dev/cre8-wc/lib/components/table/table.js');
    import('@cre8_dev/cre8-wc/lib/components/chart/chart.js');
    import('@cre8_dev/cre8-wc/lib/components/pagination/pagination.js');
  }
}
```

---

## Accessibility Best Practices

```html
<!-- Proper ARIA labels and roles -->
<cre8-button
  aria-label="Close dialog"
  role="button"
  (click)="closeDialog()">
  <cre8-icon name="close"></cre8-icon>
</cre8-button>

<!-- Form accessibility -->
<cre8-field label="Email" required>
  <input
    type="email"
    id="email"
    aria-required="true"
    aria-describedby="email-help" />
  <cre8-field-note id="email-help">
    We'll never share your email
  </cre8-field-note>
</cre8-field>

<!-- Table accessibility -->
<cre8-table role="table" aria-label="User list">
  <cre8-table-header role="rowgroup">
    <cre8-table-row role="row">
      <cre8-table-header-cell role="columnheader">Name</cre8-table-header-cell>
    </cre8-table-row>
  </cre8-table-header>
</cre8-table>
```

---

For more information, see the [Component Reference](./COMPONENT-REFERENCE.md) and [Main Documentation](./README.md).
