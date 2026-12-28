# Svelte HTML Modal

Create modals using the [`<dialog>`] element.

See examples with custom transitions:

[`<dialog>`]: https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement

- Mobile Bottom Sheet: [Vanilla][bottom-sheet-vanilla], [Tailwind][bottom-sheet-tailwind]
- Navigation Drawer[^drawer]: [Vanilla][drawer-vanilla], [Tailwind][drawer-tailwind]

[bottom-sheet-vanilla]: https://svelte.dev/playground/f2836fe6442c438bb4669909b01a6649
[bottom-sheet-tailwind]: https://svelte.dev/playground/a0aed9be296941789518feae7be14dd0
[drawer-vanilla]: https://svelte.dev/playground/36abfa721dcb4c3199203a2ed581b910
[drawer-tailwind]: https://svelte.dev/playground/176300bf01b346eebc156abee781f6ac

[^drawer]: Set `scrollbar-gutter: stable` on `<html>` to prevent layout shift.

## Features

Requires Svelte v5 and runes mode.

- **State Management**: Open and close modals with a single `$state(boolean)`
- **Backdrop Control**: Close the modal by clicking anywhere outside of it
- **Accessibility**: Native `<dialog>` element with focus trap and <kbd>Esc</kbd> support
- **Event Handling**: Selected `<dialog>` event handlers. See [Component Props](#component-props)
- **SSR Support**: The modal can be opened(shown) before Svelte hydration
- **[Browser Support]**: Works in 96.66% of browsers as of November, 2024

[Browser Support]: https://caniuse.com/dialog

## Usage

To upgrade from previous versions, see the [migration guide](/docs/migration.md).

```shell
pnpm add svelte-html-modal -D
npm i svelte-html-modal -D
```

```css
/* Add to your global CSS file (e.g. src/routes/layout.css) */
/* For Tailwind v4 users, place it inside `@layer base` */
/* See https://tailwindcss.com/docs/adding-custom-styles */

body:has(dialog:modal) {
  overflow: hidden;
  touch-action: none;
}

dialog:modal {
  overscroll-behavior: contain;
}
```

> [!NOTE]
> `modal.show()` and `modal.close()` are also available. See [Component Methods](#component-methods).

```svelte
<!-- See src/routes/docs/+page.svelte -->

<script>
  import { Modal } from 'svelte-html-modal';

  // Client-side JavaScript is required to display the modal.
  // See https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/showModal
  let isOpen = $state(false);

  const open = () => (isOpen = true);
  const close = () => (isOpen = false);
</script>

<button type="button" onclick={open}>Open Modal</button>

<!-- The wrapper <div> is used for styling. -->
<!-- See the <style> element below. -->
<div class="modal-wrapper">
  <Modal bind:isOpen closeOnBackdropClick={true} closeOnEscapeKey={true}>
    <strong>Close the Modal</strong>
    <ul>
      <li>Click on the backdrop</li>
      <li>Press the <kbd>Esc</kbd> key</li>
      <li>
        <button type="button" onclick={close}>JavaScript Button</button>
      </li>
      <li>
        <!-- See https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form#method -->
        <form method="dialog">
          <button>Submit Button</button>
        </form>
      </li>
    </ul>
  </Modal>
</div>

<!-- Vanilla CSS -->
<style>
  /* Style <dialog> within the .modal-wrapper element. */
  /* See https://svelte.dev/docs/svelte/scoped-styles */
  .modal-wrapper :global {
    > dialog {
      margin: auto; /* Tailwind preflight sets this to 0 */
      width: 20rem;
      border-radius: 0.375rem;
      padding: 1rem;
      &::backdrop {
        backdrop-filter: blur(8px) brightness(0.5);
      }
    }
  }
</style>
```

Tailwind CSS v4 class names can be passed directly to the `class` prop — no wrapper `<div>` needed:

```svelte
<Modal
  class="m-auto w-80 rounded-md p-4 backdrop:backdrop-blur backdrop:backdrop-brightness-50"
></Modal>
```

> [!NOTE]  
> For fullscreen modal, override max-size values:

```css
dialog {
  /* Override user-agent dialog:modal max-sizes. */
  max-height: 100%; /* calc((100% - 6px) - 2em); */
  max-width: 100%; /* calc((100% - 6px) - 2em); */
}
```

### Custom Transitions

Adapted from the [Tailwind examples above](#svelte-html-modal).

Centered modal, fades in while sliding up:

```svelte
<Modal
  bind:isOpen
  closeOnBackdropClick
  class={[
    'm-auto w-100 rounded-md p-4',
    'backdrop:backdrop-blur-sm backdrop:backdrop-brightness-50',
    // dialog transition
    'translate-y-8 opacity-0 duration-300',
    'open:translate-y-0 open:opacity-100',
    'starting:open:translate-y-8 starting:open:opacity-0',
    'motion-safe:transition motion-safe:supports-overlay:transition-discrete',
    // backdrop transition
    'backdrop:opacity-0 backdrop:duration-200',
    'open:backdrop:opacity-100 starting:open:backdrop:opacity-0',
    'motion-safe:backdrop:transition motion-safe:supports-overlay:backdrop:transition-discrete',
  ]}
></Modal>
```

Navigation drawer, slides in from the right:

```svelte
<Modal
  bind:isOpen
  closeOnBackdropClick
  class={[
    'm-0 ml-auto h-full max-h-none w-100 p-4',
    'backdrop:backdrop-blur-sm backdrop:backdrop-brightness-50',
    // dialog transition
    'translate-x-full opacity-0 duration-300',
    'open:translate-x-0 open:opacity-100',
    'starting:open:translate-x-full starting:open:opacity-0',
    'motion-safe:transition motion-safe:supports-overlay:transition-discrete',
    // backdrop transition
    'backdrop:opacity-0 backdrop:duration-200',
    'open:backdrop:opacity-100 starting:open:backdrop:opacity-0',
    'motion-safe:backdrop:transition motion-safe:supports-overlay:backdrop:transition-discrete',
  ]}
></Modal>
```

## Default Options

```json
{
  "closeOnBackdropClick": false,
  "closeOnEscapeKey": true
}
```

## Component Props

<!-- See dist/types/Modal.d.svelte.ts -->

```ts
type Props = {
  dialog?: HTMLDialogElement | undefined; // bindable
  isOpen?: boolean; // bindable, defaults to false
  closeOnBackdropClick?: boolean | undefined;
  closeOnEscapeKey?: boolean | undefined;
  class?: HTMLDialogAttributes['class'] | undefined;
  children?: Snippet | undefined;
} & Partial<
  Pick<
    HTMLDialogAttributes,
    | 'id' //
    | 'oncancel'
    | 'onclose'
    | 'ontransitionend'
  >
>;
```

> [!IMPORTANT]  
> In Chrome 117-159, `ontransitionend` may not fire when the modal closes. [Learn more](https://issues.chromium.org/issues/365565135)

> [!NOTE]  
> `ontransitionend` fires per property, including `::backdrop` and child transitions. Filter by `e.target`, `e.pseudoElement`, or `e.propertyName`.

## Component Methods

> [!NOTE]  
> To check if modal is open, `bind:isOpen` is still required.

```svelte
<script lang="ts">
  import { Modal } from 'svelte-html-modal';

  let modal: Modal;
</script>

<button type="button" onclick={modal.show}>Open</button>

<Modal bind:this={modal}>
  <button type="button" onclick={modal.close}>Close</button>
</Modal>
```

> [!IMPORTANT]  
> In Chrome 126-133, the modal with `closeOnEscapeKey={false}` can still be closed by pressing `Esc` twice. [Learn more](https://developer.chrome.com/blog/new-in-chrome-134)
