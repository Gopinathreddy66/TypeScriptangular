# Validation

Forms need validation to ensure users provide correct, complete data before submission. Without validation, you would need to handle data quality issues on the server, provide poor user experience with unclear error messages, and manually check every constraint.

Signal Forms provides a schema-based validation approach. Validators bind to field paths in a schema function, run automatically when values change, and expose errors through field state signals. This enables reactive validation that updates as users interact with the form.

<docs-code-multifile preview hideCode path="adev/src/content/examples/signal-forms/src/login-validation/app/app.ts">
  <docs-code header="login-validation/app/app.ts" path="adev/src/content/examples/signal-forms/src/login-validation/app/app.ts"/>
  <docs-code header="login-validation/app/app.html" path="adev/src/content/examples/signal-forms/src/login-validation/app/app.html"/>
  <docs-code header="login-validation/app/app.css" path="adev/src/content/examples/signal-forms/src/login-validation/app/app.css"/>
</docs-code-multifile>

## Validation basics

Validation in Signal Forms is defined through a schema function passed as the second argument to `form()`. The schema function receives a field path object that lets you bind validators to specific fields.

### The schema function

When creating a form, the second parameter is a schema function where you define all validation rules:

<docs-code
  header="login-validation/app/app.ts"
  path="adev/src/content/examples/signal-forms/src/login-validation/app/app.ts"
  visibleLines="[21,22,23,24,25]"
  highlight="[22,23,24]"
/>

The schema function runs once during form initialization. Validators bind to field paths using the path parameter (`fieldPath.email`, `fieldPath.password`), and validation runs automatically whenever field values change.

### How validation works

Validation in Signal Forms follows this pattern:

1. **Define validators in schema** - Bind validators to field paths in the schema function
2. **Automatic execution** - Validators run when field values change
3. **Error propagation** - Validation errors are exposed through field state signals
4. **Reactive updates** - UI automatically updates when validation state changes

Validation runs on every value change for interactive fields. Hidden and disabled fields don't run validation - their validators are skipped until the field becomes interactive again.

### Validation timing

Validators execute in this order:

1. **Synchronous validation** - All sync validators run when value changes
2. **Asynchronous validation** - Async validators run only after all sync validators pass
3. **Field state updates** - The `valid()`, `invalid()`, `errors()`, and `pending()` signals update

Synchronous validators (like `required()`, `email()`) complete immediately. Asynchronous validators (like `validateHttp()`) may take time and set the `pending()` signal to `true` while executing.

All validators run on every change - validation doesn't short-circuit after the first error. If a field has both `required()` and `email()` validators, both run, and both can produce errors simultaneously.

## Built-in validators

Signal Forms provides validators for common validation scenarios. All built-in validators accept an options object for custom error messages and conditional logic.

### required()

The `required()` validator ensures a field has a value:

```angular-ts
import { Component, signal } from '@angular/core'
import { form, Field, required } from '@angular/forms/signals'

@Component({
  selector: 'app-registration',
  imports: [Field],
  template: `
    <form>
      <label>
        Username
        <input [field]="registrationForm.username" />
      </label>

      <label>
        Email
        <input type="email" [field]="registrationForm.email" />
      </label>

      <button type="submit">Register</button>
    </form>
  `
})
export class RegistrationComponent {
  registrationModel = signal({
    username: '',
    email: ''
  })

  registrationForm = form(this.registrationModel, (fieldPath) => {
    required(fieldPath.username, { message: 'Username is required' })
    required(fieldPath.email, { message: 'Email is required' })
  })
}
```

A field is considered "empty" when:

| Condition                      | Example             |
| ------------------------------ | ------------------- |
| Value is `null` or `undefined` | `null`, `undefined` |
| Value is an empty string       | `''`                |
| Value is an empty array        | `[]`                |

For conditional requirements, use the `when` option:

```ts
registrationForm = form(this.registrationModel, (fieldPath) => {
  required(fieldPath.promoCode, {
    message: 'Promo code is required for discounts',
    when: () => this.registrationModel().applyDiscount
  })
})
```

The validator only runs when the `when` function returns `true`.

### email()

The `email()` validator checks for valid email format:

```angular-ts
import { Component, signal } from '@angular/core'
import { form, Field, email } from '@angular/forms/signals'

@Component({
  selector: 'app-contact',
  imports: [Field],
  template: `
    <form>
      <label>
        Your Email
        <input type="email" [field]="contactForm.email" />
      </label>
    </form>
  `
})
export class ContactComponent {
  contactModel = signal({ email: '' })

  contactForm = form(this.contactModel, (fieldPath) => {
    email(fieldPath.email, { message: 'Please enter a valid email address' })
  })
}
```

The `email()` validator uses a standard email format regex. It accepts addresses like `user@example.com` but rejects malformed addresses like `user@` or `@example.com`.

### min() and max()

The `min()` and `max()` validators work with numeric values:

```angular-ts
import { Component, signal } from '@angular/core'
import { form, Field, min, max } from '@angular/forms/signals'

@Component({
  selector: 'app-age-form',
  imports: [Field],
  template: `
    <form>
      <label>
        Age
        <input type="number" [field]="ageForm.age" />
      </label>

      <label>
        Rating (1-5)
        <input type="number" [field]="ageForm.rating" />
      </label>
    </form>
  `
})
export class AgeFormComponent {
  ageModel = signal({
    age: 0,
    rating: 0
  })

  ageForm = form(this.ageModel, (fieldPath) => {
    min(fieldPath.age, 18, { message: 'You must be at least 18 years old' })
    max(fieldPath.age, 120, { message: 'Please enter a valid age' })

    min(fieldPath.rating, 1, { message: 'Rating must be at least 1' })
    max(fieldPath.rating, 5, { message: 'Rating cannot exceed 5' })
  })
}
```

You can use computed values for dynamic constraints:

```ts
ageForm = form(this.ageModel, (fieldPath) => {
  min(fieldPath.participants, () => this.minimumRequired(), {
    message: 'Not enough participants'
  })
})
```

### minLength() and maxLength()

The `minLength()` and `maxLength()` validators work with strings and arrays:

```angular-ts
import { Component, signal } from '@angular/core'
import { form, Field, minLength, maxLength } from '@angular/forms/signals'

@Component({
  selector: 'app-password-form',
  imports: [Field],
  template: `
    <form>
      <label>
        Password
        <input type="password" [field]="passwordForm.password" />
      </label>

      <label>
        Bio
        <textarea [field]="passwordForm.bio"></textarea>
      </label>
    </form>
  `
})
export class PasswordFormComponent {
  passwordModel = signal({
    password: '',
    bio: ''
  })

  passwordForm = form(this.passwordModel, (fieldPath) => {
    minLength(fieldPath.password, 8, { message: 'Password must be at least 8 characters' })
    maxLength(fieldPath.password, 100, { message: 'Password is too long' })

    maxLength(fieldPath.bio, 500, { message: 'Bio cannot exceed 500 characters' })
  })
}
```

For strings, "length" means the number of characters. For arrays, "length" means the number of elements.

### pattern()

The `pattern()` validator validates against a regular expression:

```angular-ts
import { Component, signal } from '@angular/core'
import { form, Field, pattern } from '@angular/forms/signals'

@Component({
  selector: 'app-phone-form',
  imports: [Field],
  template: `
    <form>
      <label>
        Phone Number
        <input [field]="phoneForm.phone" placeholder="555-123-4567" />
      </label>

      <label>
        Postal Code
        <input [field]="phoneForm.postalCode" placeholder="12345" />
      </label>
    </form>
  `
})
export class PhoneFormComponent {
  phoneModel = signal({
    phone: '',
    postalCode: ''
  })

  phoneForm = form(this.phoneModel, (fieldPath) => {
    pattern(fieldPath.phone, /^\d{3}-\d{3}-\d{4}$/, {
      message: 'Phone must be in format: 555-123-4567'
    })

    pattern(fieldPath.postalCode, /^\d{5}$/, {
      message: 'Postal code must be 5 digits'
    })
  })
}
```

Common patterns:

| Pattern Type     | Regular Expression      | Example      |
| ---------------- | ----------------------- | ------------ |
| Phone            | `/^\d{3}-\d{3}-\d{4}$/` | 555-123-4567 |
| Postal code (US) | `/^\d{5}$/`             | 12345        |
| Alphanumeric     | `/^[a-zA-Z0-9]+$/`      | abc123       |
| URL-safe         | `/^[a-zA-Z0-9_-]+$/`    | my-url_123   |

## Validation errors

When validators fail, they produce error objects that describe what went wrong. Understanding error structure helps you provide clear feedback to users.

<!-- TODO: Uncomment when field state management guide is published

NOTE: This section covers the errors that validators produce. For displaying and using validation errors in your UI, see the [Field State Management guide](guide/forms/signal-forms/field-state-management). -->

### Error structure

Each validation error object contains these properties:

| Property  | Description                                                              |
| --------- | ------------------------------------------------------------------------ |
| `kind`    | The validation rule that failed (e.g., "required", "email", "minLength") |
| `message` | Optional human-readable error message                                    |

Built-in validators automatically set the `kind` property. The `message` property is optional - you can provide custom messages through validator options.

### Custom error messages

All built-in validators accept a `message` option for custom error text:

```angular-ts
import { Component, signal } from '@angular/core'
import { form, Field, required, minLength } from '@angular/forms/signals'

@Component({
  selector: 'app-signup',
  imports: [Field],
  template: `
    <form>
      <label>
        Username
        <input [field]="signupForm.username" />
      </label>

      <label>
        Password
        <input type="password" [field]="signupForm.password" />
      </label>
    </form>
  `
})
export class SignupComponent {
  signupModel = signal({
    username: '',
    password: ''
  })

  signupForm = form(this.signupModel, (fieldPath) => {
    required(fieldPath.username, {
      message: 'Please choose a username'
    })

    required(fieldPath.password, {
      message: 'Password cannot be empty'
    })
    minLength(fieldPath.password, 12, {
      message: 'Password must be at least 12 characters for security'
    })
  })
}
```

Custom messages should be clear, specific, and tell users how to fix the problem. Instead of "Invalid input", use "Password must be at least 12 characters for security".

### Multiple errors per field

When a field has multiple validators, each validator runs independently and can produce an error:

```ts
signupForm = form(this.signupModel, (fieldPath) => {
  required(fieldPath.email, { message: 'Email is required' })
  email(fieldPath.email, { message: 'Enter a valid email address' })
  minLength(fieldPath.email, 5, { message: 'Email is too short' })
})
```

If the email field is empty, only the `required()` error appears. If the user types "a@b", both `email()` and `minLength()` errors appear. All validators run - validation doesn't stop after the first failure.

## Custom validators

While built-in validators handle common cases, you'll often need custom validation logic for business rules, complex formats, or domain-specific constraints.

### Using validate()

The `validate()` function creates custom validators. It receives a validation function that accesses the field value and returns an error or `null`:

```angular-ts
import { Component, signal } from '@angular/core'
import { form, Field, validate } from '@angular/forms/signals'

@Component({
  selector: 'app-url-form',
  imports: [Field],
  template: `
    <form>
      <label>
        Website URL
        <input [field]="urlForm.website" />
      </label>
    </form>
  `
})
export class UrlFormComponent {
  urlModel = signal({ website: '' })

  urlForm = form(this.urlModel, (fieldPath) => {
    validate(fieldPath.website, (ctx) => {
      const value = ctx.value()

      if (!value.startsWith('https://')) {
        return {
          kind: 'https',
          message: 'URL must start with https://'
        }
      }

      return null
    })
  })
}
```

The validation function receives a `FieldContext` object with:

| Property  | Type       | Description                               |
| --------- | ---------- | ----------------------------------------- |
| `value()` | Signal     | Signal containing the current field value |
| `field`   | FieldTree  | The field tree reference                  |
| `state`   | FieldState | The field state reference                 |

Return an error object with `kind` and `message` when validation fails. Return `null` or `undefined` when validation passes.

### Reusable validators

Create reusable validator functions by wrapping `validate()`:

```ts
function url(field: any, options?: { message?: string }) {
  validate(field, (ctx) => {
    const value = ctx.value()

    try {
      new URL(value)
      return null
    } catch {
      return {
        kind: 'url',
        message: options?.message || 'Enter a valid URL'
      }
    }
  })
}

function phoneNumber(field: any, options?: { message?: string }) {
  validate(field, (ctx) => {
    const value = ctx.value()
    const phoneRegex = /^\d{3}-\d{3}-\d{4}$/

    if (!phoneRegex.test(value)) {
      return {
        kind: 'phoneNumber',
        message: options?.message || 'Phone must be in format: 555-123-4567'
      }
    }

    return null
  })
}
```

Use custom validators like built-in validators:

```ts
urlForm = form(this.urlModel, (fieldPath) => {
  url(fieldPath.website, { message: 'Please enter a valid website URL' })
  phoneNumber(fieldPath.phone)
})
```

## Cross-field validation

Cross-field validation compares or relates multiple field values.

A common scenario for cross-field validation is password confirmation:

```angular-ts
import { Component, signal } from '@angular/core'
import { form, Field, required, minLength, validate } from '@angular/forms/signals'

@Component({
  selector: 'app-password-change',
  imports: [Field],
  template: `
    <form>
      <label>
        New Password
        <input type="password" [field]="passwordForm.password" />
      </label>

      <label>
        Confirm Password
        <input type="password" [field]="passwordForm.confirmPassword" />
      </label>

      <button type="submit">Change Password</button>
    </form>
  `
})
export class PasswordChangeComponent {
  passwordModel = signal({
    password: '',
    confirmPassword: ''
  })

  passwordForm = form(this.passwordModel, (fieldPath) => {
    required(fieldPath.password, { message: 'Password is required' })
    minLength(fieldPath.password, 8, { message: 'Password must be at least 8 characters' })

    required(fieldPath.confirmPassword, { message: 'Please confirm your password' })

    validate(fieldPath.confirmPassword, (ctx) => {
      const confirmPassword = ctx.value()
      const password = ctx.fieldTreeOf(fieldPath.password).value()

      if (confirmPassword !== password) {
        return {
          kind: 'passwordMismatch',
          message: 'Passwords do not match'
        }
      }

      return null
    })
  })
}
```

The confirmation validator accesses the password field value using `ctx.fieldTreeOf(fieldPath.password).value()` and compares it to the confirmation value. This validator runs reactively - if either password changes, validation reruns automatically.

## Async validation

Async validation handles validation that requires external data sources, like checking username availability on a server or validating against an API.

### Using validateHttp()

The `validateHttp()` function performs HTTP-based validation:

```angular-ts
import { Component, signal, inject } from '@angular/core'
import { HttpClient } from '@angular/common/http'
import { form, Field, required, validateHttp } from '@angular/forms/signals'

@Component({
  selector: 'app-username-form',
  imports: [Field],
  template: `
    <form>
      <label>
        Username
        <input [field]="usernameForm.username" />

        @if (usernameForm.username().pending()) {
          <span class="checking">Checking availability...</span>
        }
      </label>
    </form>
  `
})
export class UsernameFormComponent {
  http = inject(HttpClient)

  usernameModel = signal({ username: '' })

  usernameForm = form(this.usernameModel, (fieldPath) => {
    required(fieldPath.username, { message: 'Username is required' })

    validateHttp(fieldPath.username, {
      request: (ctx) => `/api/check-username?username=${ctx.value()}`,
      onSuccess: (response: any) => {
        if (response.taken) {
          return {
            kind: 'usernameTaken',
            message: 'Username is already taken'
          }
        }
        return null
      },
      onError: (error) => ({
        kind: 'networkError',
        message: 'Could not verify username availability'
      })
    })
  })
}
```

The `validateHttp()` validator:

1. Calls the URL or request returned by the `request` function
2. Maps the successful response to a validation error or `null` using `onSuccess`
3. Handles request failures (network errors, HTTP errors) using `onError`
4. Sets `pending()` to `true` while the request is in progress
5. Only runs after all synchronous validators pass

### Pending state

While async validation runs, the field's `pending()` signal returns `true`. Use this to show loading indicators:

```ts
@if (form.username().pending()) {
  <span class="spinner">Checking...</span>
}
```

The `valid()` signal returns `false` while validation is pending, even if there are no errors yet. The `invalid()` signal only returns `true` if errors exist.

## Next steps

This guide covered creating and applying validation rules. Related guides explore other aspects of Signal Forms:

- [Form Models guide](guide/forms/signal-forms/models) - Creating and updating form models
  <!-- TODO: Uncomment when Field State Management guide is published -->
  <!-- - [Field State Management guide](guide/forms/signal-forms/field-state-management) - Using validation state in templates and displaying errors -->
