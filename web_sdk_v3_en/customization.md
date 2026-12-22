# Customization

How to make the verification flow match your product: colors, visual language, logo, texts, and UI options. These options apply to all three products. Every field and its allowed values are listed in the [API reference](api.md#publicconfig).

## Where configuration comes from

1. **The Dashboard.** Configure your contract there. That configuration is loaded every time the flow starts, by the web SDK, the button, and the hosted page. This is the preferred way to customize.
2. **`setConfig()`.** On `<become-kyc-sdk>` and `<become-button>`, `setConfig()` overrides contract values on one page, for values your page decides at runtime. The hosted page has no `setConfig()`; it uses the contract configuration.
3. **`theme-mode`.** Selects which palette is active. It is an attribute (or the `themeMode` URL parameter), not configuration. See [Theme mode](#theme-mode).

```javascript
const sdk = document.querySelector('become-kyc-sdk');

// Selects the active palette. This is not a field of setConfig().
sdk.setAttribute('theme-mode', 'dark');

sdk.setConfig({
  theming: {
    colors: {
      light: { primary: '#07a8b8' },
      dark: { primary: '#07a8b8' },
    },
  },
  branding: {
    logo: {
      url: 'https://websdk.svi.becomedigital.net/sdk/logo.svg',
      position: 'top-center',
      size: 'md',
    },
  },
  texts: {
    es: {
      intro: {
        title: 'Custom title',
      },
    },
  },
  ui: {
    hideIntroStep: true,
    presentation: {
      contentAlignment: 'center',
    },
  },
});
```

### Configuration domains

| Domain | Description | Key Options |
|--------|-------------|-------------|
| `theming` | Colors, fonts, spacing, visual language | `appearance`, `colors.light/dark`, `typography.fontFamily`, `density`, `radius`, `shadows`, `container.size` |
| `components` | Control presentation | `button.size`, `input.labelStyle` (`outside`, `static-top`, `floating`), `input.size`, `stepper.variant`, `stepper.position`, `stepper.width`, `stepper.alignment`, `closeButton.variant`, `errorBox.variant` |
| `branding` | Logo and branding assets | `logo.url`, `logo.position`, `logo.size`, `logo.opacity`, `logo.scale`, `logo.shadow`, `logo.radius`, `illustrations` |
| `texts` | Internationalized text strings | Organized by locale and namespace. See [Texts and locales](#texts-and-locales) |
| `ui` | Presentation and confirmation toggles | `confirmations`, `hideIntroHeader`, `hideIntroStep`, `hideCaptureIntro`, `hideLivenessIntro`, `showStatusIcons`, `showGuides`, `showNextSteps`, `showErrorTips`, `atdpVariant`, `presentation`, `lists`, `headerIcon` |

## Entrance animation
`ui.presentation.entrance` sets how `<become-kyc-sdk>` and `<become-button>` appear when they open. It plays once, when the verification becomes visible, after the loading indicator; moving between steps keeps the existing step fade. The hosted page opened as a link has no entrance animation, whatever this value is.
| Key | Values | Default |
|-----|--------|---------|
| `type` | `scale` (grows from slightly smaller, from the center), `slide` (travels into place), `reveal` (a short, soft travel with a slight blur), `none` (appears without animation) | `scale` |
| `direction` | `up`, `down`, `left`, `right`: the way the component travels. Used by `slide` and `reveal`; `scale` ignores it | `up` |
```js
el.setConfig({ ui: { presentation: { entrance: { type: 'slide', direction: 'up' } } } });
```
When the person has asked the operating system to reduce motion, every type becomes a short fade without movement. A changed entrance in `setConfig()` plays again, so you can preview it. An unknown value resets `ui` to its defaults, like any other invalid `ui` value.
## Theme mode

`theme-mode` (`light`, `dark`, or `system`) selects the active palette. It is not part of `setConfig()`. When the attribute is omitted, or the value is not one of those three, the active palette is `light`. `system` follows the operating system only when you set it. Color overrides belong under `theming.colors.light` and `theming.colors.dark`. A flat `theming.colors.primary` is not the supported shape, and `theming.mode` is ignored.

On `<become-kyc-sdk>`, changing `theme-mode` switches the palette without restarting the flow.

### Why theme mode is explicit

The theme mode is an **explicit client decision** because the SDK must respect each client's visual identity rather than impose a color scheme based on assumptions.

Different clients have different branding requirements:

- **Light-only:** The client's brand defines only a light visual theme.
- **Dark-only:** The client's brand defines only a dark visual theme.
- **Light and dark:** The client supports both and may select the theme according to its own user preferences or application settings.
- **Custom palettes:** A palette may contain dark-looking colors while still being the client's intended light theme. The SDK must not infer the theme from the colors themselves.

The SDK cannot reliably determine which theme is appropriate from the palette, the user's operating system, or generic assumptions about dark mode. Automatically imposing a theme could introduce colors that conflict with the client's brand identity.

Therefore, the client **must** explicitly communicate the intended theming mode through the `theme-mode` attribute (or the `themeMode` query parameter on the hosted page).

The `system` value is an **opt-in behavior** for clients that want the SDK to follow the user's system preference. It is not the universal default for branding purposes. If a client's brand requires a specific theme regardless of the user's OS setting, the client should pass `light` or `dark` explicitly.

## Colors

Each palette (`theming.colors.light`, `theming.colors.dark`) accepts the keys listed in the [API reference](api.md#theming). A key you leave out keeps the SDK default.

When you change `primary`, also set `primaryHover`, `primaryActive`, and `primaryText`, or the hover, pressed, and label colors keep the SDK defaults. The secondary and text action buttons follow `primary` until you give them their own colors (see [Buttons](#buttons)).

**Error text color**: error messages use `theming.colors.light.textError` and `theming.colors.dark.textError`. When you don't set them, error messages use the palette's `textMuted` color, so they read like the screen's description. The `alert` box keeps this color on the sunken surface with a `danger` bar; the `danger` box fills with `danger` and writes `dangerText`.

**Text colors**: three keys color the copy. `text` is the body, `textTitle` the step and dialog headings, and `textMuted` the descriptions, subtitles and tips. When you don't set `textTitle`, headings use `text`.

`theming.colors.light.shadow` and `theming.colors.dark.shadow` tint every shadow with a hex color, for example your brand color. Each mode uses its own palette's value. Leave them out and shadows stay neutral black.

## Buttons

The SDK has three kinds of button, by what the action is:

| Role | Used for | Default look |
|------|----------|--------------|
| `primary` | The main action of a screen (Continue, Start) | `contained` |
| `secondary` | The alternative action (Retake, Decline, Cancel) | `outlined` |
| `tertiary` | Text-style actions, such as retrying a step | `ghost` |

How a role looks is independent of what it is. Each role has a variant for each state, in `components.button`: `<role>Variant` at rest, `<role>HoverVariant` while hovered, and `<role>ActiveVariant` while pressed. A state you don't set keeps the one before it, so setting only `secondaryVariant: 'ghost'` makes secondary actions ghost buttons in every state.

| Variant | Background | Text | Border |
|---------|------------|------|--------|
| `contained` | The state's color | The state's text color | None |
| `outlined` | The card surface, tinted while hovered or pressed | The state's color | The state's color |
| `ghost` | None, tinted while hovered or pressed | The state's color | None |

The state's color is `<role>` at rest, `<role>Hover` while hovered, and `<role>Active` while pressed, and the text colors are `<role>Text`, `<role>HoverText`, and `<role>ActiveText`. Text colors only apply to `contained` states. A button keeps its size when a state changes variant.

A blue button with white text that turns into a blue outline on hover:

```js
sdk.setConfig({
  theming: { colors: { light: { primary: '#1d4ed8', primaryHover: '#1d4ed8', primaryActive: '#1d4ed8', primaryText: '#ffffff' } } },
  components: { button: { primaryHoverVariant: 'outlined' } },
});
```

A yellow button with blue text that inverts on hover:

```js
sdk.setConfig({
  theming: { colors: { light: {
    primary: '#facc15', primaryText: '#1e3a8a',
    primaryHover: '#1e3a8a', primaryActive: '#1e3a8a', primaryHoverText: '#facc15',
  } } },
});
```

Secondary actions as ghost buttons in your own color:

```js
sdk.setConfig({
  theming: { colors: { light: { secondary: '#7c3aed', secondaryHover: '#6d28d9' } } },
  components: { button: { secondaryVariant: 'ghost' } },
});
```

The danger buttons of the confirmation dialog and the close control keep their own colors: `danger` and `dangerText`, and [`components.closeButton`](#stepper-and-close-control).

## Gradient fills

`theming.paints.light.primary` and `theming.paints.dark.primary` give filled buttons and the stepper's completed parts a gradient instead of the flat `primary` color. Leave them out and nothing changes.

```js
sdk.setConfig({
  theming: {
    paints: {
      light: { primary: { type: 'gradient', angle: 90, stops: [{ color: '#07a8b8' }, { color: '#6d28d9' }] } },
    },
  },
});
```

Set `primaryText` to a color that reads over both ends. The fields are listed in the [API reference](api.md#theming).

## Stepper and close control

- `components.stepper.variant`: `segments` (the default; one segment per step; the current one at full color, completed ones lighter), `progress` (bar with a label), `dots` (one dot per step, the current one stretched), or `numbered` (a numbered circle per step, joined by lines; on a narrow card it shows the steps around the current one).
- `components.stepper.position`: `bottom` (default) keeps the indicator in the footer. `top-below` puts it in a row of its own right under the logo and close row, `top-above` in a row of its own over it. `top`, the earlier name of `top-below`, still works. The logo and the close control always share their row, and the stepper never moves with the logo position or the close variant. On top, the numbered circles are drawn one size smaller than `stepper.size`, so they do not compete with the step title.
- `components.stepper.width`: `compact` (default) keeps each variant at its own width. `full` spans the row: the segments or the progress bar fill it. `numbered` already spans its row.
- `components.stepper.alignment`: `left`, `center` (default) or `right`, in whichever row the stepper sits. With `full`, it places the dots and the progress label.
- `components.closeButton.variant`: `close` shows an X. `back` shows a back arrow at the start of the top bar. It leaves the flow exactly like the X, including the confirmation dialog when `ui.confirmations.close` is on, and it is still announced as "Close". With a top-left logo, the arrow comes first and the logo follows it.

The close control appears only in `overlay` mode, and not on the success screen of the result step: once the verification is sent, the finish button is the only way out, so your page always receives `userFinished`. It stays available while sending and when sending fails. The defaults keep the current look: segmented stepper in the footer and an X.

## Appearance

`theming.appearance` selects a visual language for the whole flow. Omit it, or set `classic`, and the SDK looks as it does today.

| Value | What changes |
|-------|----------------|
| `classic` | Current radii, shadows, and borders (the default) |
| `flat` | Soft corners, no elevation. Separation comes from borders |
| `material` | Medium corners, raised cards and filled buttons, sunken fields |

A preset is the baseline. These fields can still be set on their own, including together with `classic`:

| Field | Supported values | What follows it |
|-------|------------------|-----------------|
| `radius.button` | `xs`, `sm`, `md`, `lg`, `xl`, `full` | Buttons |
| `radius.input` | `xs`, `sm`, `md`, `lg`, `xl` | Fields and validation boxes |
| `radius.card` | `xs`, `sm`, `md`, `lg`, `xl` | Step card, option cards, dialogs, and review images |
| `radius.stepper` | `xs`, `sm`, `md`, `lg`, `xl`, `full` | Progress indicator |
| `shadows.card` | `none`, `xs`, `sm`, `md`, `lg`, `xl` | Step card, and on `material` the document cards and country panel |
| `shadows.modal` | `none`, `xs`, `sm`, `md`, `lg`, `xl` | Dialogs |
| `shadows.control` | `none`, `xs`, `sm`, `md`, `lg` | Buttons. When omitted, buttons follow `shadows.card` |
| `borders.width` | 0–4px | Controls and dialogs |
| `borders.style` | `solid`, `dashed`, `dotted` | Controls and dialogs |

Colors, density, font, card size, and text stay independent of the preset. The preset also sets the field label: on the border for `classic`, above the field for `flat`, and floating for `material`. `components.input.labelStyle` or `components.input.size` replaces the preset when you set it.

Resolution order, from lowest to highest:

1. Shipped values.
2. The selected preset, for radius, shadow, border, and the field label and size.
3. A field you set in that same configuration.
4. Later `setConfig()` calls replace only the explicit fields they send. Changing `appearance`, including selecting `classic`, preserves earlier explicit values from the contract and the host. The new preset supplies only fields that have never been overridden. Updating an open SDK and reopening it use the same precedence. To reset a customized field, send its desired value explicitly.

`appearance: "material"` with `shadows.card: "none"` keeps the material corners and dialog elevation, and removes the card and button shadow. `appearance: "default"` with `radius.card: "xs"` changes the card corner and leaves the rest of the current UI in place.

Lengths are drawn inside a range: the base font size within 12–24px, the border width within 0–4px, and a custom button width within 48–640px (or 10–100 `%` / `vw`). A value outside it is drawn at the nearest edge. `rem` and `em` count as 16px each, whatever the root size of your page. `getConfigContract()` lists the range of each unit (`units`).

### Font

`typography.fontFamily` selects one of the fonts that ship with the SDK: `Source Sans 3` (the default), `Inter`, `Lora`, or `JetBrains Mono`. The browser downloads only the font in use.

```javascript
sdk.setConfig({ theming: { typography: { fontFamily: 'Inter' } } });
```

The SDK does not use your page's font: the verification runs in its own frame, which cannot see fonts your page loads.

If your brand has its own font, Become can configure it for your contract. Your contract then renders in that font, with the `typography.fontFamily` you select shown while it loads. You do not load the font on your page, and no other contract can use it.

### Shadows

Shadow levels use the same size names as `radius`, from no elevation (`none`) to pronounced depth (`xl`). The step card ships with `xs`. Each level adds offset and blur, so the shadow falls below the card rather than spreading around it. On the dark backdrop of `overlay` mode, a black shadow is hard to see at any level; a shadow color reads better there.

Buttons have a lighter scale of their own that stops at `lg`. Without `shadows.control` they follow the card: `xs` and `sm` cards give `xs` buttons, `md` gives `md`, and `lg` and `xl` give `lg`. Set `shadows.control` to choose the button shadow independently, including `none` for flat buttons on a raised card.

`subtle`, `medium`, and `elevated` are also accepted, as `xs`, `md`, and `lg`. They apply to `shadows.card`, `shadows.modal`, `shadows.control`, and `branding.logo.shadow`.

```js
sdk.setConfig({
  theming: {
    shadows: { card: 'lg' },
    colors: { light: { shadow: '#5b4bd1' } },
  },
});
```

## Logo

`branding.logo.url` shows your logo at the top of the card, at `branding.logo.position` and `branding.logo.size`. `logo.size` is the height of that slot: `xs` 24px, `sm` 32px, `md` 40px, `lg` 48px, `xl` 56px. The width follows the image, up to 3.25 times the height, and the header keeps the mark clear of the close control. A square mark stays the same size it had before. A wide mark uses the full height, so it is no longer squeezed into a short strip.

`branding.logo.scale` (default `1`) zooms the artwork inside that same slot, from `0.5` to `1.5`. The slot keeps its size, so the layout does not move. Above `1`, use it when the file has an empty margin: the drawing grows and that margin is what leaves the slot; a file drawn to its edges is cut at the slot. Below `1`, the drawing shrinks toward the center of the slot. The proportions stay the same. A value outside `0.5`–`1.5` is drawn at the nearest end. `1` leaves the file as it is.

A transparent `logo.background` does not inset the artwork. A color fills the slot and adds padding around the image.

The logo corner is `branding.logo.radius` (shipped `lg`, 16px) and its elevation is `branding.logo.shadow`: `none` (default), `xs`, `sm`, `md`, or `lg`, the same scale as buttons. Neither follows `radius.card` or `shadows.card`. The logo shadow uses the shadow color too.

## Illustrations

`branding.illustrations` replaces the flow's own graphics with your images, one URL per place:

| Place | Where it shows | When the URL is empty |
|-------|----------------|-----------------------|
| `captureIntro` | The illustration on the document preparation screen | The default illustration |
| `livenessIntro` | The illustration on the selfie preparation screen | The default illustration |
| `statusSuccess` | The Completed icon on the final success screen, only when `ui.showStatusIcons` is `true` | The default icon |
| `statusError` | The icon on error screens (capture, selfie, and result), only when `ui.showStatusIcons` is `true` | The default icon |
| `statusLoading` | The loading indicator on waiting screens, only when `ui.showStatusIcons` is `true` | The default indicator |
| `closeConfirmation` | Above the title of the close confirmation | No image |

```javascript
sdk.setConfig({
  branding: {
    illustrations: {
      captureIntro: { url: 'https://cdn.example.com/brand/document.svg', position: 'left' },
      statusSuccess: { url: 'https://cdn.example.com/brand/success.svg', scale: 1.2 },
      statusError: { url: 'https://cdn.example.com/brand/error.svg' },
    },
  },
});
```

`captureIntro` and `livenessIntro` also take `position`: `left`, `center` (default), or `right`. It places the illustration, yours or the default one, horizontally in the screen or over the title (`ui.headerIcon.<step>` `default` or `above`). It is independent of `ui.presentation.contentAlignment`: the text keeps its own alignment. With `inline` the illustration sits in the title's line, so it follows the title and `position` has no effect.

Every place also takes `scale` (default `1`, from `0.5` to `1.5`, like `logo.scale`). It zooms the image inside the space it is given, never that space, so the screen layout stays the same. Above `1`, a file drawn to its edges is cut at the edge of that space.

Each image is drawn as an image file, so it keeps its own colors: the theme colors do not recolor it. It fits inside the space of the graphic it replaces and keeps its proportions. The Completed, error, and loading images take the place of the whole default icon, circle included, so use a file that is complete on its own. A loading image is drawn still: animate it inside the file if you want motion. With `ui.showStatusIcons` set to `false` no status icon shows, whatever the URL. The images are decorative; the screen text describes the step. If a file cannot be loaded, the place shows what it shows with an empty URL. Host the files wherever you like. The URL must be `https://` or `http://`, a relative path, a `blob:` URL, or a `data:image/` URL; any other address is ignored and the place shows what it shows with an empty URL. The same rule applies to `logo.url`, where an ignored address shows no logo. Keep them light: a large file delays the screen it is on.

## Content alignment

`ui.presentation.contentAlignment` (`left`, `center` default, or `justify`) aligns the content of every screen and of the dialogs: titles, descriptions, policy and legal text, the status icon, tip lists, info cards, the photo under review, and the close confirmation.

- `left`: everything starts at the left edge.
- `center`: text is centered. A list or a card is centered as a block, and its rows stay left-aligned inside it so their bullets and numbers line up.
- `justify`: running text is justified, and lists and cards take the full width with justified text. Titles stay left (justifying a short line only spreads its words). Icons, photos and the guide link stay at the left. The tip pills spread across the row.

Some elements keep their own alignment on purpose:

- Form fields: labels, hints and errors align with the text inside the field.
- Option rows, such as the document types, are buttons and keep the full width with left text.
- The buttons follow `ui.presentation.ctaAlignment`, and the stepper follows `components.stepper.alignment`.
- The preparation illustrations follow `branding.illustrations.<place>.position`.
- The `Powered by` line is always centered.

## Card size and density

`theming.container.size` limits how wide the card grows (`adaptive`, `sm`, `md`, or `lg`). `adaptive` fills a phone-width container and is a panel in a wider one, from 28rem growing to 32rem as the container gets wider. When the container is wider than the card, the card height follows the card width instead of filling the container. `theming.density` changes the spacing (`compact`, `comfortable`, or `spacious`): the card padding, the gaps between sections, steps, and list items, and the margins around them, on every screen and at every width. It does not change the size of buttons or fields; `components.button.size` and `components.input.size` do that. `comfortable` is the default layout. How the card fills your page is described in [Layout](web-sdk.md#layout).

## Intro voice

The document and selfie steps open on one intro screen: the step title and one line under it, the illustration, the `<step>.intro.prepare` tips and the start button. It has no close of its own; the SDK close in the card header works as on every screen. `ui.showGuides` (default `true`) only controls the voice: with `true` the intro is narrated, a mute control sits on the top corner of the illustration, and the start button shows the countdown (`<step>.guide.reviewing`) and waits until the voice ends or is muted. With `false` the screen is the same, with no voice and no mute control. To skip the intro itself, use `ui.hideCaptureIntro` or `ui.hideLivenessIntro`.

`ui.showNextSteps` (default `true`) shows the "what happens next" steps on the result success screen. `ui.showErrorTips` (default `true`) shows the advice card on error screens: an interrupted capture, a rejected document photo or selfie, and a failed submission. With `false`, the screen keeps its title, message, and actions. The numbered steps that explain how to allow the camera are not tips and always show, because they are how the person continues.

```javascript
sdk.setConfig({
  ui: { showGuides: false },
});
```

## Type

`theming.typography.fontFamily` and `theming.typography.fontSizeBase` work as before. `theming.typography.scale` is `sm`, `md`, `lg`, or `xl`. `md` (the default) keeps the current size. The scale multiplies the base size for text that inherits it.

Titles use `theming.colors.light.textTitle` and `theming.colors.dark.textTitle`. They default to the palette's `text`, and follow your `text` when you set it without them. Subtitles keep `textMuted`. Warning, danger, success, and `textError` stay separate.

## Status icons

`ui.showStatusIcons` (default `false`) shows a Completed icon on the final success screen and an Error icon on error screens. Loading indicators are always shown. If you omit the key, the icons stay hidden.

With the key on, every status screen (loading, error, success) shows its icon in the same circle, at the same size and place, so the title and the buttons do not move between states. With the key off, none of them has that circle: the title opens the screen, and a loading screen shows a small spinner before its title. The welcome and selection screens never show it.

```javascript
sdk.setConfig({
  ui: { showStatusIcons: true },
  theming: { colors: { light: { textError: '#5b6478' } } },
});
```

## Intro headers

`ui.headerIcon` sets, screen by screen, where the welcome, document and selfie screens put their icon or illustration. Each screen accepts only the placements designed for it. The defaults, `none` on the welcome screen and `content` on the others, keep each screen as it is today:

| Key | Values | What the value does |
|-----|--------|---------------------|
| `headerIcon.intro` | `none`, `inline` | `inline`: an icon in a circle of the primary color before the header, with `intro.header.reminder` as a small line over `intro.header.description`, and a divider in `theming.colors.*.iconAccent` under them. `intro.title` and `intro.journey.lead` follow under the divider |
| `headerIcon.capture` | `content`, `above`, `inline` | `content`: the illustration in the screen, above the tips. `above`: the document illustration (yours from `branding.illustrations.captureIntro`, or the default one) over the title, at the file's own size up to 96px. `inline`: your illustration at icon size before the title text, or a small document icon in the title's color when the URL is empty |
| `headerIcon.liveness` | `content`, `above`, `inline` | The same for the selfie screen, with `branding.illustrations.livenessIntro` and a face icon. Where `above` and `content` place the illustration horizontally is `branding.illustrations.<place>.position` |

On the welcome screen with `inline`, an empty `intro.title` leaves only the lead under the divider, because the header already shows `intro.header.description`. `ui.hideIntroHeader` removes the header and the lead, never `intro.title`. On the document and selfie screens the graphic is placed by `branding.illustrations.<place>.position`, and the narrated guide never shows it. With `inline`, your illustration is drawn at icon size, or the SDK's own icon when the URL is empty. The texts are the same keys whatever the placement.

```javascript
sdk.setConfig({
  ui: {
    headerIcon: { intro: 'inline', capture: 'above', liveness: 'inline' },
    lists: { variant: 'unordered' },
  },
  texts: {
    es: {
      intro: {
        title: 'Te damos la bienvenida',
        header: { reminder: 'Antes de empezar', description: 'Verifiquemos tu identidad' },
      },
    },
  },
});
```

## Tip lists

`ui.lists.variant` sets how every list of tips is drawn: the welcome, document and selfie preparation tips, the photo review checklists, the tips while the SDK waits, and the advice on rejection and error screens.

| Value | How the tips look |
|-------|-------------------|
| `ordered-styled` | Each tip leads with its number in a tinted tile |
| `unordered-styled` | Each tip leads with a dot in the same tile |
| `ordered-simple` | A conventional numbered list |
| `unordered-simple` | A conventional bulleted list |

Leave it unset and each list takes the look of its screen: `ordered-styled` on the welcome, preparation and review screens, `unordered-styled` on the loading, rejection and error screens. A value you set applies to every tip list. Every variant keeps the tip descriptions. Lists of steps, such as the camera permission steps and what happens next, stay numbered: only their style (tiles or plain) follows the variant. The tiles use `theming.colors.*.primary`; the simple markers use `theming.colors.*.iconAccent`, which matches `text` until you set it. `ordered` and `unordered`, the earlier names, are read as `ordered-simple` and `unordered-simple`.

```javascript
sdk.setConfig({
  ui: { lists: { variant: 'ordered' } },
});
```

## Texts and locales

The `locale` attribute (or URL parameter) selects which texts are shown. The SDK ships its texts in Spanish (`es`). Texts for other locales, such as `en` or `pt`, come from your contract configuration or from `setConfig({ texts })`. Any string missing for the selected locale is shown in Spanish.

Texts are grouped by locale and namespace: `texts.<locale>.<namespace>.<key>`. The namespaces are listed in the [API reference](api.md#texts). Edit them in the Dashboard. To change one string on a page:

```javascript
sdk.setConfig({
  texts: {
    en: {
      intro: { title: 'Verify your identity' },
    },
  },
});
```

The sentence shown when startup fails is also a text (`errors.startup`). Override it before the element starts. See [Troubleshooting](troubleshooting.md#startup-failures).

### Welcome screen

The welcome screen outlines the verification: a numbered list of what the person will do, built from the steps your contract runs, and a short "before you start" panel. The texts are:

| Key | What it is |
|-----|------------|
| `intro.title` | The screen heading. Defaults to "Verifica tu identidad". `ui.hideIntroHeader` does not hide it. Set it to an empty string to use `intro.header.description` as the heading |
| `intro.header.description` | The header title, shown with `intro.journey.lead` as one group under the heading. Defaults to "Antes de comenzar". It is not shown when it repeats `intro.title` |
| `intro.journey.lead` | The header subtitle, under the header title and above the list |
| `intro.journey.document.title`, `.description` | Shown when the flow includes the document steps |
| `intro.journey.selfie.title`, `.description` | Shown when the flow includes the selfie |
| `intro.journey.confirmation.title` | The closing line under the list, about the final review. Shown when the flow includes the result |
| `intro.prepare.title` | Panel heading |
| `intro.prepare.items.document.title` | Shown when the flow includes the document steps |
| `intro.prepare.items.lighting.title` | Shown when the flow includes the document capture or the selfie |
| `intro.prepare.items.camera.title` | Shown when the flow includes the document capture or the selfie. Tells the user the camera will be requested |

An empty description is not shown.

The document and selfie screens open with their own short list of tips for that photo. Each tip has a label and a shorter line under it:

| Key | What it is |
|-----|------------|
| `capture.intro.prepare.title`, `liveness.intro.prepare.title` | Line above the list |
| `capture.intro.prepare.items.original`, `.uncovered`, `.reflections` (`.title`, `.description`) | Document tips |
| `liveness.intro.prepare.items.uncovered`, `.lighting`, `.camera` (`.title`, `.description`) | Selfie tips |

The three screens use the same keys under `prepare`: a `title` and keyed `items`. An empty heading, label or line under it is not shown. A tip without a label is not shown.

### Data treatment terms

Whether the data treatment terms step runs is part of your contract configuration. `ui.atdpVariant` only chooses how the terms are shown:

| `ui.atdpVariant` | On the step | Full policy |
|------------------|-------------|-------------|
| `inline` (default, also when omitted) | `atdp.policy`, scrollable | On the step |
| `modal` | `atdp.shortPolicy` | In a dialog, opened from a `#atdp` link in the short text |

Both texts are markdown. In `atdp.shortPolicy`, write the link that opens the dialog as `[aviso de privacidad](#atdp)`; it never changes the page URL.

```js
sdk.setConfig({
  ui: { atdpVariant: 'modal' },
  texts: {
    es: {
      atdp: {
        shortPolicy: 'Para continuar, autoriza el tratamiento de tus datos según nuestro [aviso de privacidad](#atdp).',
        policy: '## Aviso de privacidad\n\n...',
      },
    },
  },
});
```

Every other link in either text (`https://`, `mailto:`, `tel:`, a bare web or email address) opens in a new tab or window, never in the page that runs the verification. Other kinds of links are shown as text.

`atdp.markdown` is the previous name of `atdp.policy` and is still read as `atdp.policy`. When both are sent, `atdp.policy` is used.

### Document and selfie headings

Each screen's title says what the screen is about. A wait is a status heading with a line under it, and an interruption takes an error heading. No screen inherits the intro's title.

| Screen | Title, subtitle |
|--------|-----------------|
| Document intro | `capture.title`, `capture.intro.subtitle` |
| Automatic document capture | `capture.auto.title`, `capture.auto.subtitle` |
| Manual document capture | `capture.manualFront.title` or `capture.manualBack.title`, `capture.auto.subtitle` |
| Camera starting, document being checked | `capture.autoCaptureLoading` and `capture.loadingDescription`; `capture.analyzing` and `capture.analyzingDescription` |
| Interrupted document capture | `errors.title` (`errors.cameraDeniedTitle` when the camera is denied) |
| Selfie intro | `liveness.intro.title`, `liveness.intro.subtitle` |
| Selfie camera | `liveness.capture.title`, `liveness.capture.subtitle` |
| Selfie camera starting, selfie being checked | `liveness.processing.title` and `.subtitle`; `liveness.review.validating` |
| Reviews and rejections | see the table below |

### Photo review and rejection

After each photo, the person reviews it against a short list of requirements. If the photo is rejected, the same requirements appear under a line that introduces the next attempt.

| Key | What it is |
|-----|------------|
| `capture.review.title`, `.subtitle` | Document review heading |
| `liveness.review.title`, `.subtitle` | Selfie review heading |
| `liveness.review.validating` | Shown while the selfie is being checked |
| `capture.requirements.items.front`, `.legible`, `.reflections`, `.original` (`.title`, `.description`) | Document requirements |
| `liveness.requirements.items.complete`, `.single`, `.sharp`, `.uncovered` (`.title`, `.description`) | Selfie requirements |
| `capture.rejected.title`, `liveness.rejected.title` | Rejection heading. The reason appears below it |
| `capture.rejected.retryTitle`, `liveness.rejected.retryTitle` | Line above the requirements on a rejection |
| `capture.review.retake`, `.submit`; `liveness.recapture`, `liveness.confirm` | Review buttons |
| `liveness.accessoryError.*` | Rejection for accessories: heading, the lead line and each accessory's name |

The requirements are labels with a shorter line under each one. Where space is short, only the labels are shown.

Each list's heading also names the list for screen readers, so a list has no separate accessible label.

### Waiting, error and result screens

Waiting screens show a card of tips under their title; error and result screens show what to do next. Each card is a text list: a `title` and keyed `items`, each with a `title` and, where listed, a `description`. An empty heading, label or line is not shown, and a card with no labels is not shown.

| Key | What it is |
|-----|------------|
| `capture.waitTips.items.document`, `.lighting` (`.title`) | Tips while the camera is prepared for the document |
| `capture.loadingDescription` | Line under the title of that screen |
| `capture.analyzingDescription` | Line under the title while the document photo is checked |
| `liveness.waitTips.items.face`, `.lighting` (`.title`) | Tips while the selfie is prepared. The title and the line under it are `liveness.processing.title` and `.subtitle` |
| `result.waitTips.items.window`, `.connection` (`.title`) | Tips while the verification is sent |
| `result.next.items.review`, `.notify` (`.title`, `.description`) | Numbered steps on the success screen, under "what happens next". Not shown on document reading (OCR) flows |
| `result.retryTips.items.lighting`, `.frame`, `.connection` (`.title`) | Advice on the error screen, before trying again |
| `errors.title` | Heading of an error screen that has no heading of its own |
| `errors.cameraDeniedTitle` | Heading of the screens that need the camera permission |
| `errors.cameraHelp.items.settings`, `.allow` (`.title`, `.description`) | Numbered steps to allow the camera on those screens |
| `capture.viewGuide` | Button back to the document intro on that screen. Not shown with `ui.hideCaptureIntro` |
| `capture.guide.reviewing`, `liveness.guide.reviewing` | Label of the start button on the document and selfie intros while the voice plays (`ui.showGuides`) and holds it. `{seconds}` is replaced by the countdown; without it, no count is shown |
| `liveness.guide.distance` | Label on the selfie intro illustration |
| `capture.guide.mute`, `.unmute` and the same under `liveness.guide` | Accessible names of the voice toggle. `capture.guide.title`, `capture.guide.hint`, `liveness.guide.title`, `liveness.guide.hint`, `capture.guide.framed`, `capture.guide.close`, `liveness.guide.close` and `liveness.viewGuide` are no longer used: the intro's title and its one line are the card heading (`capture.title` and `capture.intro.subtitle`, `liveness.intro.title` and `.subtitle`). A configuration that sends them still loads |
| `documentType.passportSublabel`, `documentType.drivingLicenseSublabel` | Line under the passport and driving license options. `documentType.nationalIdSublabel` is the national ID's |

Every `title` of these cards is the small heading inside the card (`capture.waitTips.title`, `result.next.title`, `errors.cameraHelp.title`, and so on).
