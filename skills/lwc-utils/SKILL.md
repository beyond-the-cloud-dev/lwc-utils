---
name: lwc-utils
description: Error messages and toast notifications in Lightning Web Components with LWC Utils (c/errorService and c/toast). Use when a Lightning Web Component shows a toast, handles an error from Apex, a wire, lightning/uiRecordApi or a record form, reads error.body.message, or dispatches ShowToastEvent, in a project that contains the toast and errorService components.
---

# LWC Utils

Two modules: `c/toast` shows a toast, and `c/errorService` turns any Salesforce error into one readable text.

## Rules

1. Don't use `ShowToastEvent`. Use `Toast.Builder(this)`.
2. Don't read `error.body.message` yourself. Errors from Apex, wires, record forms and validation rules all have different shapes. `reduceErrors(error)` handles them.
3. Pass the error object straight to `.message(error)`. The toast calls `reduceErrors` for you.
4. End the chain with one of the `show...()` methods. Without it nothing appears.
5. Keep `toast` and `errorService` in the project's own source. Modules from the installed `btcdev` package (LWC Utils 0.1.0) can't be imported: `btcdev/toast` fails with `No MODULE named btcdev:toast found`.

## Toast

```javascript
import { LightningElement, api } from 'lwc';
import Toast from 'c/toast';
import closeOrder from '@salesforce/apex/OrderController.closeOrder';

export default class CloseOrderButton extends LightningElement {
    @api recordId;
    isSaving = false;

    async handleClick() {
        this.isSaving = true;

        try {
            await closeOrder({ orderId: this.recordId });
            Toast.Builder(this).message('The order is closed.').showSuccess();
        } catch (error) {
            Toast.Builder(this).label('Order not closed').message(error).sticky().showError();
        } finally {
            this.isSaving = false;
        }
    }
}
```

| Method | What it does |
|---|---|
| `.label(text)` | Title. Without it the title is `Success`, `Error`, `Warning` or `Info` |
| `.message(textOrError)` | Text, an error object or a list of errors |
| `.sticky()` | Stays until the user closes it. Use it for errors |
| `.labelLinks(links)`, `.messageLinks(links)` | Links inside the texts |
| `.showSuccess()`, `.showError()`, `.showWarning()`, `.showInfo()` | Show the toast. They return nothing |

- In a child class, a callback or a helper module, pass the component, not `this` of the helper: `Toast.Builder(component)`.
- Use arrow functions in `.then()` and `.catch()`, so that `this` is still the component.
- Don't use `.pester()`. The toast module behind it, `lightning/toast`, documents only the modes `dismissible`, which is the default, and `sticky`.

### Links

```javascript
Toast.Builder(this)
    .label('Account created')
    .message('Open {0}')
    .messageLinks([{ url: '/lightning/r/Account/' + this.accountId + '/view', label: 'Acme' }])
    .showSuccess();
```

## Error text without a toast

```javascript
import { LightningElement, wire } from 'lwc';
import { reduceErrors } from 'c/errorService';
import getOrders from '@salesforce/apex/OrderController.getOrders';

export default class OrderList extends LightningElement {
    orders;
    errorMessage;

    @wire(getOrders)
    wiredOrders({ data, error }) {
        if (data) {
            this.orders = data;
            this.errorMessage = undefined;
        } else if (error) {
            this.orders = undefined;
            this.errorMessage = reduceErrors(error);
        }
    }
}
```

`reduceErrors` takes one error or a list and returns one text, with several messages joined by a comma. For `null` or `undefined` it returns an empty text.

In a wire, show errors in the template. A toast there can appear again each time the wire runs.

## Jest tests

`lightning/toast` may be missing from your Jest setup. Mock the module of this library:

```javascript
const mockBuilder = {
    label: jest.fn().mockReturnThis(),
    message: jest.fn().mockReturnThis(),
    sticky: jest.fn().mockReturnThis(),
    showSuccess: jest.fn(),
    showError: jest.fn()
};

jest.mock('c/toast', () => ({ __esModule: true, default: { Builder: () => mockBuilder } }));
```

Then assert `expect(mockBuilder.showError).toHaveBeenCalled()`. Variables used inside `jest.mock` must start with `mock`.

## Common mistakes

| Mistake | Fix |
|---|---|
| `Toast.Builder(this).message('Saved');` shows nothing | Add `.showSuccess()` |
| `.message(error.body.message)` | `.message(error)` |
| `.message(JSON.stringify(error))` | `.message(error)` |
| `new Toast()` | `Toast.Builder(this)` |
| `import { Toast } from 'c/toast'` | `import Toast from 'c/toast'`. It is the default export |
| `import reduceErrors from 'c/errorService'` | `import { reduceErrors } from 'c/errorService'`. It is a named export |
