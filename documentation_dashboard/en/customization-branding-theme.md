# Logo, colors, typography and design

The tabs gather all settings organized by topic. Use them to change something you cannot select in the preview, or to review all values at once. What you change in the editor is reflected in the matching tab.

Option lists show values as the system defines them (for example `center`, `top`, `md`, `contained`).

### Branding

Here you set the **logo** and the **illustrations** your customer sees.

![Branding tab, with the logo settings](./assets/customization-tab-branding.png)

**Logo**

1. Paste the **Image URL**. It must be a public link that opens without signing in and, preferably, starts with `https`. If you leave it empty, no logo is shown.
2. Type the **Alternative text**: the description read by screen readers.
3. Adjust **Size**, **Position**, **Background**, **Opacity**, **Scale**, **Shadow** and **Radius**.

Above the URL you see the loaded image. If the image does not load, a notice appears in its place: check that the link is correct.

**Illustrations**

Below the logo there is a group for each illustration in the flow that you can replace with your own image: the document introduction, the selfie introduction, the completed state and the closing confirmation.

![Illustrations on the Branding tab](./assets/customization-tab-branding-illustrations.png)

1. Paste the **Image URL**, with the same conditions as the logo.
2. For the document and selfie introductions, also choose the **Position** (`left`, `center` or `right`).

If you leave the URL empty, the flow shows its default illustration.

You can also click the illustration inside the preview (for example, in the **Capture** step): the editor shows that illustration's URL and position.

![Element editor open on the document introduction illustration](./assets/customization-editor-illustration.png)

The options on this tab come from the verification system: if it adds a new illustration, it appears here with no further changes. If the contract has a saved setting that this version no longer recognizes, it is shown with the notice *not part of this SDK version; kept as is* and is not lost when you save.

### Theme

The **Theme** tab is split into three parts: **Colors**, **Typography** and **Design**.

**Colors.** There are two independent palettes, **Light** and **Dark**. The preview shows the one you are editing. Switching palette does not count as an unsaved change.

![Theme, Colors section](./assets/customization-tab-theme-colors.png)

Colors are grouped: Brand, Text on brand, Text, Surfaces, Borders, States and Others. Click a color to edit it: type its code (for example `#07a8b8`) or choose the shade in the swatch. **Make transparent** leaves the color without fill.

**Typography.** The font family, the base size and the type scale.

![Theme, Typography section](./assets/customization-tab-theme-typography.png)

**Design.** The appearance style, the density, the container size, the corners of buttons, fields, cards and the step bar, the border width and style, and the shadows.

![Theme, Design section](./assets/customization-tab-theme-design.png)

### Components

The options for each piece of the flow:

- **Button:** size, width mode (and custom width, if you choose it) and the style of the primary, secondary and tertiary buttons.
- **Text field:** size and label style.
- **Stepper (step bar):** whether it is shown, its variant and its size.
- **Error box:** variant.
- **Close button:** variant.

![Components tab](./assets/customization-tab-components.png)

### UI

How content is placed and how the flow behaves:

- **Content:** horizontal and vertical alignment. Depending on your configuration, also the style of the data authorization and of lists.
- **Action buttons:** alignment and layout.
- **Intro:** hide the introduction step or only its header, and hide the capture or liveness introduction.
- **Visual aids:** show guides and status icons.
- **Confirmations:** ask for confirmation before rejecting the data authorization or before closing the flow.

![UI tab](./assets/customization-tab-ui.png)

Some options only appear if your flow includes them. If you hide the introduction step, you can no longer select it in the preview: to show it again, use this tab.
