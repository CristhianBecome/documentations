# Changing an element by clicking the preview

Click the button, field, card or any other element you want to change. The **Element editor** opens with what can be modified for that element.

1. In the step list, choose the screen.
2. Click the element. Anything with nothing editable does not respond to the click.
3. The editor opens next to what you selected.

![Element editor open on the main button of the introduction](./assets/customization-element-editor.png)

### What the editor shows

**The top** shows which step you are on and which element you selected, in case you need to describe it to support. Below are labels:

- **Texts**, **Theme**, **Components**, **UI** and **Branding** show which type of settings it includes.
- **Language: ES** shows the language of the text.
- **Shared** appears when the change affects more than one element.

You can ignore the short description and the **Technical details**: they are meant for support and are in English.

**The body** groups the settings into sections:

| Section | What it contains |
|---|---|
| **Value** | The main content, usually a text. |
| **Content** | Other texts related to the element. |
| **Appearance** | Colors, typeface, radii and shadows. |
| **Layout** | Sizes, alignments and density. |
| **Behavior** | Switches to show or hide parts of the screen. |

If a section has many rows, it shows the first ones. **See N more** expands the rest and **See less** collapses them again.

![Editor with the Appearance section expanded](./assets/customization-editor-more.png)

> Row names (*Primary*, *Button size*…) come from the verification system and are in English.

### Changing a value

Click the row you want to modify. Only one field is open at a time.

- **A text:** type it and press **Done**.
  ![Text being edited in the panel](./assets/customization-editor-text-editing.png)
- **A color:** click the color circle and choose the shade in the picker. Its code is also shown.
- **An option** (size, radius, alignment, shadow, variant): click the row and choose from the list. When you choose, the field closes.
  ![Radius row open as a list of options](./assets/customization-editor-select.png)
- **A switch** under **Behavior:** click to turn it on or off.

To close a field without choosing anything, press **Escape**. Pressing **Escape** with no field open closes the editor. You can also close it with the **X**. Clicking outside does not close it, so you can keep selecting other elements.

### Moving and resizing the editor

Drag its header to move it. To make it wider, drag its right edge. It opens next to the preview, without covering the element, and does not move when you select another element; if you move or widen it, it stays where you left it. Changing step does not close it.

### Each screen's card

Click an empty area of the card, near its edge, to open that screen's general settings: shadow, radius, background and border colors, density, container size and alignments.

![Settings of a step's card](./assets/customization-editor-step-card.png)

### How far each change reaches

| If you change… | It applies to… |
|---|---|
| The **text** from the editor | **All languages** of the contract, even if the label says "Language: ES". |
| A **color**, the **typeface**, a **radius**, a **shadow**, the **density** or an **alignment** | The whole flow, not just that element. For example, changing the text color from a title changes it in all texts. |
| Anything marked **Shared** | All elements that use it. |

![Step bar editor, marked as Shared](./assets/customization-editor-shared-stepper.png)

*The step bar is a shared element: the variant and colors apply to all screens.*

Because the editor writes the text in all languages at once, **do not use it to translate**. If the contract has more than one language, edit each text from the **Texts** tab, which writes only in the selected language. With the panel expanded, clicking a text in the preview opens it there directly.
