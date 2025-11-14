# Custom Controls

NOTE: This guide assumes familiarity with [Signal Forms essentials](essentials/signal-forms).

Angular's built-in form controls (input, select, textarea) handle common cases, but applications often need specialized inputs. A date picker with calendar UI, a rich text editor with formatting toolbar, or a tag selector with autocomplete all require custom implementations.

Signal Forms works with any component that implements specific interfaces. A **control interface** defines the properties and signals that allow your component to communicate with the form system. When your component implements one of these interfaces, the `[field]` directive automatically connects your control to form state, validation, and data binding.

## Creating a basic custom control

Let's start with a minimal implementation and add features as needed.

### Minimal input control

A basic custom input needs two things:

1. Implement the `FormValueControl` interface so the `Field` directive will recognize it as a form control
2. Provide a `value` model signal

```angular-ts
import { Component, model, ChangeDetectionStrategy } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { FormValueControl } from '@angular/forms/signals';

@Component({
  selector: 'app-basic-input',
  imports: [FormsModule],
  template: `
    <div class="basic-input">
      <input
        type="text"
        [(ngModel)]="value"
        placeholder="Enter text..."
      />
    </div>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class BasicInput implements FormValueControl<string> {
  /** The current input value */
  value = model<string>('');
}
```

### Minimal checkbox control

A checkbox-style control needs two things:

1. Implement the `FormCheckboxControl` interface so the `Field` directive will recognize it as a form control
2. Provide a `checked` model signal

```angular-ts
import { Component, model, ChangeDetectionStrategy } from '@angular/core';
import { FormCheckboxControl } from '@angular/forms/signals';

@Component({
  selector: 'app-basic-toggle',
  template: `
    <button
      type="button"
      [class.active]="checked()"
      (click)="toggle()"
    >
      <span class="toggle-slider"></span>
    </button>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class BasicToggle implements FormCheckboxControl {
  /** Whether the toggle is checked */
  checked = model<boolean>(false);

  toggle() {
    this.checked.update(val => !val);
  }
}
```

### Using your custom control

Once you've created a control, you can use it anywhere you would use a built-in input by adding the `Field` directive to it:

```angular-ts
import { Component, signal, ChangeDetectionStrategy } from '@angular/core';
import { form, Field, required } from '@angular/forms/signals';
import { BasicInput } from './basic-input';
import { BasicToggle } from './basic-toggle';

@Component({
  imports: [Field, BasicInput, BasicToggle],
  template: `
    <form>
      <label>
        Email
        <app-basic-input [field]="registrationForm.email" />
      </label>

      <label>
        Accept terms
        <app-basic-toggle [field]="registrationForm.acceptTerms" />
      </label>

      <button
        type="submit"
        [disabled]="registrationForm().invalid()"
      >
        Register
      </button>
    </form>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class Registration {
  registrationModel = signal({
    email: '',
    acceptTerms: false
  });

  registrationForm = form(this.registrationModel, (fieldPath) => {
    required(fieldPath.email, { message: 'Email is required' });
    required(fieldPath.acceptTerms, { message: 'You must accept the terms' });
  });
}
```

The `[field]` directive works identically for custom controls and built-in inputs. Signal Forms treats them the same - validation runs, state updates, and data binding works automatically.

## Understanding control interfaces

Now that you've seen custom controls in action, let's explore how they integrate with Signal Forms.

### Control interfaces

The `BasicInput` and `BasicToggle` components you created implement specific control interfaces that tell Signal Forms how to interact with them.

#### FormValueControl

`FormValueControl` is the interface for most input types - text inputs, number inputs, date pickers, select dropdowns, and any control that edits a single value. When your component implements this interface:

- **Required property**: Your component must provide a `value` model signal
- **What the Field directive does**: Binds the form field's value to your control's `value` signal

IMPORTANT: Controls implementing `FormValueControl` must NOT have a `checked` property

#### FormCheckboxControl

`FormCheckboxControl` is the interface for checkbox-like controls - toggles, switches, and any control that represents a boolean on/off state. When your component implements this interface:

- **Required property**: Your component must provide a `checked` model signal
- **What the Field directive does**: Binds the form field's value to your control's `checked` signal

IMPORTANT: Controls implementing `FormCheckboxControl` must NOT have a `value` property

### Optional state properties

Both `FormValueControl` and `FormCheckboxControl` extend `FormUiControl` - a base interface that provides optional properties for integrating with form state. You saw the `disabled` input in the examples above - there are many more properties you can add to make your controls respond to form state.

All properties are optional. Implement only what your control needs.

#### Interaction state

Track when users interact with your control:

| Property  | Purpose                                          |
| --------- | ------------------------------------------------ |
| `touched` | Whether the user has interacted with the field   |
| `dirty`   | Whether the value differs from its initial state |

#### Validation state

Display validation feedback to users:

| Property   | Purpose                                 |
| ---------- | --------------------------------------- |
| `errors`   | Array of current validation errors      |
| `invalid`  | Whether the field has validation errors |
| `pending`  | Whether async validation is in progress |
| `required` | Whether the field is required           |

#### Visibility state

Control whether users can interact with your field:

| Property          | Purpose                                                  |
| ----------------- | -------------------------------------------------------- |
| `disabled`        | Whether the field is disabled                            |
| `disabledReasons` | Reasons why the field is disabled                        |
| `readonly`        | Whether the field is readonly (visible but not editable) |
| `hidden`          | Whether the field is hidden from view                    |

NOTE: `disabledReasons` is an array of `DisabledReason` objects. Each object has a `field` property (reference to the field tree) and an optional `message` property. Access the message via `reason.message`.

#### Validation constraints

Receive validation constraint values from the form:

| Property    | Purpose                                       |
| ----------- | --------------------------------------------- |
| `min`       | Minimum numeric value                         |
| `max`       | Maximum numeric value                         |
| `minLength` | Minimum string length                         |
| `maxLength` | Maximum string length                         |
| `pattern`   | Array of regular expression patterns to match |

#### Field metadata

| Property | Purpose                    |
| -------- | -------------------------- |
| `name`   | The field's name attribute |

The "[Adding state signals](#adding-state-signals)" section below shows how to implement these properties in your controls.

### How the Field directive works

The `[field]` directive detects which interface your control implements and automatically binds the appropriate signals:

```angular-ts
import { Component, signal, ChangeDetectionStrategy } from '@angular/core';
import { form, Field, required } from '@angular/forms/signals';
import { CustomInput } from './custom-input';
import { CustomToggle } from './custom-toggle';

@Component({
  selector: 'app-my-form',
  imports: [Field, CustomInput, CustomToggle],
  template: `
    <form>
      <app-custom-input [field]="userForm.username" />
      <app-custom-toggle [field]="userForm.subscribe" />
    </form>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class MyForm {
  formModel = signal({
    username: '',
    subscribe: false
  });

  userForm = form(this.formModel, (fieldPath) => {
    required(fieldPath.username, { message: 'Username is required' });
  });
}
```

TIP: For complete coverage of creating and managing form models, see the [Form Models guide](guide/forms/signal-forms/models).

When you bind `[field]="userForm.username"`, the Field directive:

1. Detects your control implements `FormValueControl`
2. Binds `userForm.username().value()` to your control's `value` model signal
3. Binds form state signals (`disabled()`, `errors()`, etc.) to your control's optional input signals
4. Updates occur automatically through Signal Forms' reactivity

## Adding state signals

The minimal controls shown above work, but they don't respond to form state. You can add optional input signals to make your controls react to disabled state, display validation errors, and track user interaction.

Here's a comprehensive example that implements common state properties:

```angular-ts
import { Component, model, input, ChangeDetectionStrategy } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { FormValueControl } from '@angular/forms/signals';
import type { ValidationError, DisabledReason, WithOptionalField } from '@angular/forms/signals';

@Component({
  selector: 'app-stateful-input',
  imports: [FormsModule],
  template: `
    @if (!hidden()) {
      <div class="input-container">
        <input
          type="text"
          [(ngModel)]="value"
          [disabled]="disabled()"
          [readonly]="readonly()"
          [class.invalid]="invalid()"
          [attr.aria-invalid]="invalid()"
          (blur)="touched.set(true)"
        />

        @if (invalid() && touched()) {
          <div class="error-messages" role="alert">
            @for (error of errors(); track error.kind) {
              <span class="error">{{ error.message }}</span>
            }
          </div>
        }

        @if (disabled() && disabledReasons().length > 0) {
          <div class="disabled-reasons">
            @for (reason of disabledReasons(); track reason.field) {
              <span>{{ reason.message }}</span>
            }
          </div>
        }
      </div>
    }
  `,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class StatefulInput implements FormValueControl<string> {
  // Required
  value = model<string>('');

  // Writable interaction state - control updates these
  touched = model<boolean>(false);

  // Read-only state - form system manages these
  disabled = input<boolean>(false);
  disabledReasons = input<readonly WithOptionalField<DisabledReason>[]>([]);
  readonly = input<boolean>(false);
  hidden = input<boolean>(false);
  invalid = input<boolean>(false);
  errors = input<readonly WithOptionalField<ValidationError>[]>([]);
}
```

As a result, you can use the control with validation and state management:

```angular-ts
import { Component, signal, ChangeDetectionStrategy } from '@angular/core';
import { form, Field, required, email } from '@angular/forms/signals';
import { StatefulInput } from './stateful-input';

@Component({
  imports: [Field, StatefulInput],
  template: `
    <form>
      <label>
        Email
        <app-stateful-input [field]="loginForm.email" />
      </label>
    </form>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class Login {
  loginModel = signal({ email: '' });

  loginForm = form(this.loginModel, (fieldPath) => {
    required(fieldPath.email, { message: 'Email is required' });
    email(fieldPath.email, { message: 'Enter a valid email address' });
  });
}
```

When the user types an invalid email, the Field directive automatically updates `invalid()` and `errors()`. Your control can display the validation feedback.

### Signal types for state properties

Most state properties use `input()` (read-only from the form). Use `model()` for `touched` when your control updates it on user interaction. The `touched` property uniquely supports `model()`, `input()`, or `OutputRef` depending on your needs.

## Value transformation

Controls sometimes display values differently than the form model stores them - a date picker might display "January 15, 2024" while storing "2024-01-15", or a currency input might show "$1,234.56" while storing 1234.56.

Use `computed()` signals (from `@angular/core`) to transform the model value for display, and handle input events to parse user input back to the storage format:

```ts
export class CurrencyInput implements FormValueControl<number> {
  value = model<number>(0);  // Stores numeric value (1234.56)

  displayValue = computed(() => {
    return this.value().toFixed(2).replace(/\B(?=(\d{3})+(?!\d))/g, ','); // Shows "1,234.56"
  });

  handleInput(input: string) {
    const num = parseFloat(input.replace(/[^0-9.]/g, ''));
    if (!isNaN(num)) this.value.set(num);
  }
}
```

Bind `displayValue()` to your template's display (like `[ngModel]`), and use `handleInput()` to convert user input back to the model format.

## Validation integration

Controls display validation state but don't perform validation. Validation happens in the form schema - your control receives `invalid()` and `errors()` signals from the Field directive and displays them (as shown in the StatefulInput example above).

The Field directive also passes validation constraint values like `required`, `min`, `max`, `minLength`, `maxLength`, and `pattern`. Your control can use these to enhance the UI:

```ts
export class NumberInput implements FormValueControl<number> {
  value = model<number>(0);

  // Constraint values from schema validators
  required = input<boolean>(false);
  min = input<number | undefined>(undefined);
  max = input<number | undefined>(undefined);
}
```

When you add `min()` and `max()` validators to the schema, the Field directive passes these values to your control. Use them to apply HTML5 attributes or show constraint hints in your template.

IMPORTANT: Don't implement validation logic in your control. Define validators in the form schema and let your control display the results:

```typescript
// Avoid: Validation in control
export class BadControl implements FormValueControl<string> {
  value = model<string>('')
  isValid() { return this.value().length >= 8 } // Don't do this!
}

// Good: Validation in schema, control displays results
accountForm = form(this.accountModel, fieldPath => {
  minLength(fieldPath.password, 8, { message: 'Password must be at least 8 characters' })
})
```

## Next steps

This guide covered building custom controls that integrate with Signal Forms. Related guides explore other aspects of Signal Forms:

- [Form Models guide](guide/forms/signal-forms/models) - Creating and updating form models
  <!-- TODO: Uncomment when guides are available -->
  <!-- - [Field State Management guide](guide/forms/signal-forms/field-state-management) - Using form state signals -->
  <!-- - [Validation guide](guide/forms/signal-forms/validation) - Adding validation to your forms -->
