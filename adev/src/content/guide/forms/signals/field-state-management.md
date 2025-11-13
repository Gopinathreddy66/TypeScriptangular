# Field state management

Good form user experience centers around the ability to react to user interactions and provide proper feedback. Without access to validation state and interaction tracking, you would need to manually track whether users have interacted with fields, manage error visibility, and coordinate form submission state.

Signal Forms' field states solves this by providing reactive signals for validation status (such as `valid`, `invalid`, `errors`), interaction tracking (such as `touched`, `dirty`), and visibility (such as `disabled`, `hidden`).

## Understanding field state

When you create a form with the `form()` function, it returns a **field tree** - an object structure that mirrors your form model. Each field in the tree is accessible via dot notation (like `form.email`).

### Accessing field state

When you call any field in the field tree as a function (like `form.email()`), it returns a `FieldState` object containing reactive signals that track the field's validation, interaction, and visibility state. For example, the `invalid()` signal tells you whether the field has validation errors:

```ts
import { Component, signal } from '@angular/core'
import { form, Field } from '@angular/forms/signals'

@Component({
  selector: 'app-registration',
  imports: [Field],
  template: `
    <input type="email" [field]="registrationForm.email" />
    @if (registrationForm.email().invalid()) {
    <p>Please enter a valid email</p>
    }
  `
})
export class RegistrationComponent {
  registrationModel = signal({
    email: '',
    password: ''
  })

  registrationForm = form(this.registrationModel)
}
```

In this example, the template checks `registrationForm.email().invalid()` to determine whether to display an error message.

### Field state signals

The most commonly used signal is `value()`, which provides access to the field's current value:

```ts
const emailValue = registrationForm.email().value()
console.log(emailValue) // Current email string
```

Beyond `value()`, field state includes signals for validation, interaction tracking, and visibility control:

| Category                              | Signal       | Description                                                        |
| ------------------------------------- | ------------ | ------------------------------------------------------------------ |
| **[Validation](#validation-state)**   | `valid()`    | Field passes all validation rules and has no pending validators    |
|                                       | `invalid()`  | Field has validation errors                                        |
|                                       | `errors()`   | Array of validation error objects                                  |
|                                       | `pending()`  | Async validation in progress                                       |
| **[Interaction](#interaction-state)** | `touched()`  | User has focused and blurred the field (if interactive)            |
|                                       | `dirty()`    | User has changed the value from its initial state (if interactive) |
| **[Visibility](#visibility-state)**   | `disabled()` | Field is disabled and doesn't affect parent form state             |
|                                       | `hidden()`   | Field is conditionally hidden and doesn't affect parent form state |
|                                       | `readonly()` | Field is readonly and doesn't affect parent form state             |

These signals enable you to build responsive form user experiences that react to user behavior. The sections below explore each category in detail.

## Validation state

Validation state signals tell you whether a field is valid and what errors it contains.

NOTE: This guide focuses on **using** validation state in your templates and logic (such as reading `valid()`, `invalid()`, `errors()` to display feedback). For information on **defining** validation rules and creating custom validators, see the Validation guide (coming soon).

### Checking validity

Use `valid()` and `invalid()` to check validation status:

```angular-ts
@Component({
  template: `
    <input type="email" [field]="loginForm.email" />

    @if (loginForm.email().invalid()) {
    <p class="error">Email is invalid</p>
    } @if (loginForm.email().valid()) {
    <p class="success">Email looks good</p>
    }
  `
})
export class LoginComponent {
  loginModel = signal({ email: '', password: '' })
  loginForm = form(this.loginModel)
}
```

| Signal      | Returns `true` when                                             |
| ----------- | --------------------------------------------------------------- |
| `valid()`   | Field passes all validation rules and has no pending validators |
| `invalid()` | Field has validation errors                                     |

Both can be `false` simultaneously when async validation is pending because the field isn't valid yet (validation not complete) but also isn't invalid (no errors found yet).

### Reading validation errors

Access the array of validation errors with `errors()`. Each error object contains:

| Property  | Description                                                                            |
| --------- | -------------------------------------------------------------------------------------- |
| `kind`    | The validation rule that failed (such as "required" or "email")                        |
| `message` | Optional human-readable error message                                                  |
| `field`   | Reference to the `FieldTree` where the error occurred (included for form-level errors) |

NOTE: The `message` property is optional. Validators can provide custom error messages, but if not specified, you may need to map error `kind` values to your own messages.

Here's an example of how to display errors in your template:

```angular-ts
@Component({
  template: `
    <input type="email" [field]="loginForm.email" />

    @if (loginForm.email().errors().length > 0) {
      <div class="errors">
        @for (error of loginForm.email().errors(); track error.kind) {
          <p>{{ error.message }}</p>
        }
      </div>
    }
  `
})
```

This approach loops through all errors for a field, displaying each error message to the user.

### Pending validation

The `pending()` signal indicates async validation is in progress:

```angular-ts
@Component({
  template: `
    <input type="email" [field]="signupForm.email" />

    @if (signupForm.email().pending()) {
      <p>Checking if email is available...</p>
    }

    @if (signupForm.email().invalid() && !signupForm.email().pending()) {
      <p>Email is already taken</p>
    }
  `
})
```

This signal enables you to show loading states while async validation executes.

## Interaction state

Interaction state tracks whether users have interacted with fields, enabling patterns like "show errors only after the user has touched a field."

### Touched state

Showing validation errors immediately as a user begins typing creates a poor experience - the user sees an error before they've had a chance to complete their input. The `touched()` signal solves this by tracking whether a user has focused a field and then moved away from it.

The `touched()` signal becomes `true` when a user focuses and then blurs a field through user interaction (not programmatically). Hidden, disabled, and readonly fields are non-interactive and don't become touched:

```angular-ts
@Component({
  template: `
    <input type="email" [field]="loginForm.email" />

    @if (loginForm.email().touched() && loginForm.email().invalid()) {
      <p class="error">Please enter a valid email</p>
    }
  `
})
```

Combining `touched()` with `invalid()` ensures errors appear only after users have had a chance to finish their input, creating a more forgiving form experience.

### Dirty state

Forms often need to detect whether data has actually changed - for example, to warn users about unsaved changes or to enable a save button only when necessary. The `dirty()` signal tracks whether the current value differs from the initial value.

The `dirty()` signal becomes `true` when the field value differs from its initial value:

```angular-ts
@Component({
  template: `
    <form>
      <input [field]="profileForm.name" />
      <input [field]="profileForm.bio" />

      @if (profileForm().dirty()) {
      <p class="warning">You have unsaved changes</p>
      }
    </form>
  `
})
export class ProfileComponent {
  profileModel = signal({ name: 'Alice', bio: 'Developer' })
  profileForm = form(this.profileModel)
}
```

Use `dirty()` for "unsaved changes" warnings or to enable save buttons only when data has changed.

### Touched vs dirty

These signals track different user interactions:

| Signal      | When it becomes true                                                                    |
| ----------- | --------------------------------------------------------------------------------------- |
| `touched()` | User has focused and blurred an interactive field (even if they didn't change anything) |
| `dirty()`   | User has changed the value of an interactive field (even if they never blurred it)      |

A field can be in different combinations:

| State                  | Scenario                                                  |
| ---------------------- | --------------------------------------------------------- |
| Touched but not dirty  | User focused and blurred the field but made no changes    |
| Dirty but not touched  | Value changed without user interaction                    |
| Both touched and dirty | User focused the field, changed the value, and blurred it |

Note: Hidden, disabled, and readonly fields are non-interactive - they don't become touched or dirty from user interactions.

## Visibility state

Visibility state signals control whether fields are interactive, editable, or visible. Disabled, hidden, and readonly fields are non-interactive. They don't affect whether their parent form is valid, touched, or dirty.

### Disabled fields

The `disabled()` signal indicates whether a field accepts user input. Disabled fields appear in the UI but users cannot interact with them:

```ts
import { Component, signal } from '@angular/core'
import { form, Field, disabled } from '@angular/forms/signals'

@Component({
  selector: 'app-order',
  imports: [Field],
  template: `
    <input
      [field]="orderForm.couponCode"
      [disabled]="orderForm.couponCode().disabled()"
    />

    @if (orderForm.couponCode().disabled()) {
    <p class="info">Coupon code is only available for orders over $50</p>
    }
  `
})
export class OrderComponent {
  orderModel = signal({
    total: 25,
    couponCode: ''
  })

  orderForm = form(this.orderModel, fieldPath => {
    disabled(fieldPath.couponCode, () => this.orderModel().total < 50)
  })
}
```

Disabled fields don't contribute to the parent form's validation state. Even if a disabled field would be invalid, the parent form can still be valid.

### Hidden fields

The `hidden()` signal indicates whether a field is conditionally hidden. Use `hidden()` with `@if` to show or hide fields based on conditions:

```ts
import { Component, signal } from '@angular/core'
import { form, Field, hidden } from '@angular/forms/signals'

@Component({
  selector: 'app-profile',
  imports: [Field],
  template: `
    <label>
      <input type="checkbox" [field]="profileForm.isPublic" />
      Make profile public
    </label>

    @if (!profileForm.publicUrl().hidden()) {
    <label>
      Public URL
      <input [field]="profileForm.publicUrl" />
    </label>
    }
  `
})
export class ProfileComponent {
  profileModel = signal({
    isPublic: false,
    publicUrl: ''
  })

  profileForm = form(this.profileModel, fieldPath => {
    hidden(fieldPath.publicUrl, () => !this.profileModel().isPublic)
  })
}
```

Hidden fields don't participate in validation. If a required field is hidden, it won't prevent form submission.

### Readonly fields

The `readonly()` signal indicates whether a field is readonly. Readonly fields display their value but users cannot edit them:

```ts
import { Component, signal } from '@angular/core'
import { form, Field, readonly } from '@angular/forms/signals'

@Component({
  selector: 'app-account',
  imports: [Field],
  template: `
    <label>
      Username (cannot be changed)
      <input
        [field]="accountForm.username"
        [readonly]="accountForm.username().readonly()"
      />
    </label>

    <label>
      Email
      <input [field]="accountForm.email" />
    </label>
  `
})
export class AccountComponent {
  accountModel = signal({
    username: 'johndoe',
    email: 'john@example.com'
  })

  accountForm = form(this.accountModel, fieldPath => {
    readonly(fieldPath.username, () => true)
  })
}
```

Like disabled and hidden fields, readonly fields are non-interactive and don't affect parent form state.

### When to use each

| State        | Use when                                                            | User can see it | User can interact | Contributes to validation |
| ------------ | ------------------------------------------------------------------- | --------------- | ----------------- | ------------------------- |
| `disabled()` | Field temporarily unavailable (such as based on other field values) | Yes             | No                | No                        |
| `hidden()`   | Field not relevant in current context                               | No (with @if)   | No                | No                        |
| `readonly()` | Value should be visible but not editable                            | Yes             | No                | No                        |

## Form-level state

The root form is also a field in the field tree. When you call it as a function, it also returns a `FieldState` object that aggregates the state of all child fields.

### Accessing form state

```angular-ts
@Component({
  template: `
    <form>
      <input [field]="loginForm.email" />
      <input [field]="loginForm.password" />

      <button [disabled]="!loginForm().valid()">Sign In</button>
    </form>
  `
})
export class LoginComponent {
  loginModel = signal({ email: '', password: '' })
  loginForm = form(this.loginModel)
}
```

In this example, the form is valid only when all child fields are valid. This allows you to enable/disable submit buttons based on overall form validity.

### Form-level signals

Because the root form is a field, it has the same signals (`valid()`, `invalid()`, `touched()`, `dirty()`, etc.). However, these signals behave differently - they aggregate the state of all child fields:

| Signal      | Form-level behavior                                            |
| ----------- | -------------------------------------------------------------- |
| `valid()`   | All interactive fields are valid and no validators are pending |
| `invalid()` | At least one interactive field has validation errors           |
| `pending()` | At least one interactive field has pending async validation    |
| `touched()` | User has touched at least one interactive field                |
| `dirty()`   | User has modified at least one interactive field               |

### When to use form-level vs field-level

| Use form-level state for             | Use field-level state for       |
| ------------------------------------ | ------------------------------- |
| Submit button enabled/disabled state | Individual field error messages |
| "Save" button state                  | Field-specific styling          |
| Overall form validity checks         | Per-field validation feedback   |
| Unsaved changes warnings             | Conditional field visibility    |

## State propagation

Field state propagates from child fields up through parent field groups to the root form.

### How child state affects parent forms

When a child field becomes invalid, its parent field group becomes invalid, and so does the root form. When a child becomes touched or dirty, the parent field group and root form reflect that change. This aggregation allows you to check validity at any level - field, group, or entire form.

```ts
const userModel = signal({
  profile: {
    firstName: '',
    lastName: ''
  },
  address: {
    street: '',
    city: ''
  }
})

const userForm = form(userModel)

// If firstName is invalid, profile is invalid
userForm.profile.firstName().invalid() === true
// → userForm.profile().invalid() === true
// → userForm().invalid() === true
```

### Hidden, disabled, and readonly fields

Hidden, disabled, and readonly fields are non-interactive and don't affect parent form state:

```ts
const orderModel = signal({
  customerName: '',
  requiresShipping: false,
  shippingAddress: ''
})

const orderForm = form(orderModel, {
  shippingAddress: {
    hidden: () => !orderModel().requiresShipping
  }
})
```

In this example, when `shippingAddress` is hidden, it doesn't affect form validity. As a result, even if `shippingAddress` is empty and required, the form can be valid.

This behavior prevents hidden, disabled, or readonly fields from blocking form submission or affecting validation, touched, and dirty state.

## Using state in templates

Field state signals integrate seamlessly with Angular templates, enabling reactive form user experiences without manual event handling.

### Conditional error display

Show errors only after a user has interacted with a field:

```angular-ts
@Component({
  template: `
    <label>
      Email
      <input type="email" [field]="signupForm.email" />
    </label>

    @if (signupForm.email().touched() && signupForm.email().invalid()) {
      <p class="error">{{ signupForm.email().errors()[0].message }}</p>
    }
  `
})
export class SignupComponent {
  signupModel = signal({ email: '', password: '' })
  signupForm = form(this.signupModel)
}
```

This pattern prevents showing errors before users have had a chance to complete their input. Errors appear only after the user touches the field.

### Conditional field visibility

Use the `hidden()` signal with `@if` to show or hide fields conditionally:

```ts
import { Component, signal } from '@angular/core'
import { form, Field, hidden } from '@angular/forms/signals'

@Component({
  selector: 'app-order',
  imports: [Field],
  template: `
    <label>
      <input type="checkbox" [field]="orderForm.requiresShipping" />
      Requires shipping
    </label>

    @if (!orderForm.shippingAddress().hidden()) {
    <label>
      Shipping Address
      <input [field]="orderForm.shippingAddress" />
    </label>
    }
  `
})
export class OrderComponent {
  orderModel = signal({
    requiresShipping: false,
    shippingAddress: ''
  })

  orderForm = form(this.orderModel, fieldPath => {
    hidden(fieldPath.shippingAddress, () => !this.orderModel().requiresShipping)
  })
}
```

Hidden fields don't participate in validation, allowing the form to be submitted even if the hidden field would otherwise be invalid.

## Using field state in component logic

Field state signals work with Angular's reactive primitives like `computed()` and `effect()` for advanced form logic.

### Validation checks before submission

Check form validity in component methods:

```ts
export class RegistrationComponent {
  registrationModel = signal({
    username: '',
    email: '',
    password: ''
  })

  registrationForm = form(this.registrationModel)

  async onSubmit() {
    // Guard against invalid submissions
    if (!this.registrationForm().valid()) {
      console.error('Form is invalid')
      return
    }

    // Wait for any pending async validation
    if (this.registrationForm().pending()) {
      console.log('Waiting for validation...')
      return
    }

    const data = this.registrationModel()
    await this.api.register(data)
  }
}
```

This ensures only valid, fully-validated data reaches your API.

### Derived state with computed

Create computed signals based on field state to automatically update when the underlying field state changes:

```ts
export class PasswordComponent {
  passwordModel = signal({ password: '', confirmPassword: '' })
  passwordForm = form(this.passwordModel)

  // Compute password strength indicator
  passwordStrength = computed(() => {
    const password = this.passwordForm.password().value()
    if (password.length < 8) return 'weak'
    if (password.length < 12) return 'medium'
    return 'strong'
  })

  // Check if all required fields are filled
  allFieldsFilled = computed(() => {
    return (
      this.passwordForm.password().value().length > 0 &&
      this.passwordForm.confirmPassword().value().length > 0
    )
  })
}
```

### Programmatic state changes

While field state typically updates through user interactions (typing, focusing, blurring), you sometimes need to control it programmatically. Common scenarios include revealing all errors when a user tries to submit an invalid form, or resetting a form after successful submission.

#### Revealing all errors on submit

When a user clicks "Submit" on an invalid form, you want to show all validation errors immediately, even for untouched fields. Use `markAsTouched()` to mark all fields as touched recursively:

```ts
export class RegistrationComponent {
  registrationModel = signal({ username: '', email: '', password: '' })
  registrationForm = form(this.registrationModel)

  onSubmit() {
    // Reveal all errors by marking everything as touched
    this.registrationForm().markAsTouched()

    if (!this.registrationForm().valid()) {
      // User can now see all validation issues
      return
    }

    this.submitToServer()
  }
}
```

This pattern ensures users see all validation issues at once, making it clear what needs to be fixed before the form can be submitted.

#### Resetting forms after submission

After successfully submitting a form, you typically want to return it to its initial state - clearing both user interaction history and field values. The `reset()` method clears the touched and dirty flags but doesn't change field values, so you need to update your model separately:

```ts
export class ContactComponent {
  contactModel = signal({ name: '', email: '', message: '' })
  contactForm = form(this.contactModel)

  async onSubmit() {
    if (!this.contactForm().valid()) return

    await this.api.sendMessage(this.contactModel())

    // Clear interaction state (touched, dirty)
    this.contactForm().reset()

    // Clear values
    this.contactModel.set({ name: '', email: '', message: '' })
  }
}
```

This two-step reset ensures the form is ready for new input without showing stale error messages or dirty state indicators.

## Styling based on validation state

You can apply custom styles to your form by binding CSS classes based on the validation state:

```angular-ts
@Component({
  template: `
    <input
      type="email"
      [field]="form.email"
      [class.is-invalid]="form.email().touched() && form.email().invalid()"
      [class.is-valid]="form.email().touched() && form.email().valid()"
    />
  `,
  styles: `
    input.is-invalid {
      border: 2px solid #dc3545;
      background-color: #fff5f5;
    }

    input.is-valid {
      border: 2px solid #28a745;
    }
  `
})
```

TIP: Combine `touched()` with validation state to avoid showing styles prematurely.

## Next steps

Here are other related guides on Signal Forms:

- [Form Models guide](guide/forms/signal-forms/models) - Creating models and updating values
- Validation guide - Defining validation rules and custom validators (coming soon)
