# Changing texts

The **Texts** tab is the most convenient way to review and correct all the flow's messages, and the only one that lets you work **language by language**.

### Choosing language and step

1. In **Language**, choose the language you want to edit. The base language is `es`.
2. Choose which texts to see:
   - **Steps:** the texts of each screen in the flow. When you change step in the preview, the list changes with it.
   - **Globals:** the texts repeated across the whole flow. They are split into three groups: `common` (common buttons and messages), `errors` (errors) and `confirmation` (confirmations).

![Global texts, with their three groups](./assets/customization-texts-globals.png)

### Finding a text

Each list shows how many texts it has. To find one:

- Type in **Search text or key**. It searches both the content and the internal name of the text.
- Use the filters **All**, **Empty** and **Customized**. Each one shows how many texts there are.

![Text search with the All, Empty and Customized filters](./assets/customization-texts-search.png)

Texts are grouped into sections you can collapse or expand. A dot next to the name means that text is already customized.

### Editing a text

1. Click the text in the list. It opens right there.
2. Type the new content. The preview changes as you type.
3. Check the character count below.

You can also **click the text directly in the preview**: the panel opens on the **Texts** tab and leaves the field ready to type.

![A title selected in the preview and opened on the Texts tab](./assets/customization-texts-from-preview.png)

If you make a mistake, press **Undo** (it appears while the field has changes) to return to the previous value. If you empty the field, the system uses its default text, shown as a hint inside the field.

Some texts are lists (for example, tips). In them you can type each item, remove it with the delete button, or add one with **Add suggestion**.

### Adding a language

1. Press the **+** button next to the language selector.
2. Type the two-letter code (for example `en`, `fr` or `pt`) and press **Add**.
3. Select the new language in the list and type its texts.

![Field to type the new language code](./assets/customization-add-language.png)

The code must match the language your integration uses when it starts the verification. Texts you leave empty are shown in Spanish. Codes with a region, such as `pt-br`, are not accepted.

### Deleting a language

Select the language and press the trash icon. Confirmation is requested and all texts of that language are deleted. The change is not final until you press **Save**. The base language (`es`) cannot be deleted.
