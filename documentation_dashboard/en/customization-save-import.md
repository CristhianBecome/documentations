# Saving, refreshing, copying, importing and exporting

The buttons are at the top right.

### Save

**Save** becomes active as soon as you make a change, from the editor or from a tab.

![Top bar with Save active after a change](./assets/customization-header-dirty.png)

When you press it, the configuration is saved to the contract and from then on it is what your customers see. There is no draft or separate publish step.

![Configuration saved notice](./assets/customization-save-toast.png)

If something fails, you will see **The configuration could not be saved**. Your changes stay on screen and you can try again.

If you try to leave the screen with unsaved changes, you are warned before losing them.

### Refresh

**Refresh** discards what you have not saved and reloads the contract's saved configuration. If there are pending changes, it asks for confirmation first.

![Notice when refreshing with unsaved changes](./assets/customization-refresh-confirm.png)

It is also how you see changes someone else saved, because the screen does not update by itself.

The element editor has no **Undo**. To go back on a text, use **Undo** on the **Texts** tab. For any other value, set the previous one back by hand or press **Refresh** to discard everything.

### Copy from

Use it to start from another contract's configuration in your company, for example when several contracts must look the same. It only appears if you have more than one contract.

1. Press **Copy from**.
2. In **Source contract**, open the list and choose the contract.
   ![Copy configuration from another contract window](./assets/customization-copy-from.png)
   ![Source contract list](./assets/customization-copy-from-list.png)
3. Press **Copy**.
4. If your contract already has a different configuration, you are asked whether you want to replace it. If the source contract has nothing saved, you are warned that the current contract will return to default values.

The copy is only applied in the editor. Review the result and press **Save** to confirm it, or **Refresh** to discard it. The tabs you can edit are copied; the rest stay as they were.

### Import / Export

**Import / Export** opens a window with both actions. At the top it shows the contract they affect: the one you have selected.

![Import and export configuration window](./assets/customization-import-export.png)

**Export configuration** downloads a file with the configuration you see on screen, including unsaved changes. The file name includes the contract number (for example `become-sdk-config-1001.json`). It is useful to hand over to the technical team that integrates the verification, or to keep a copy and import it later.

**Import configuration** loads a previously exported file into the selected contract:

1. Press **Import configuration** and choose the file.
2. The whole file is checked before anything is applied. If everything is fine, confirmation is requested, because the file replaces what you are editing.
   ![Confirmation before importing](./assets/customization-import-confirm.png)
3. Press **Import configuration**. The result appears in the preview and the tabs.
   ![Notice of configuration imported into the editor](./assets/customization-import-applied.png)
4. Review the result and press **Save** to confirm it, or **Refresh** to discard it.

If the file is not valid, nothing is imported and the window explains why: it is not a configuration, it is empty, or it contains settings this version does not accept. In that case the settings with problems are listed.

![Error when importing an unsupported file](./assets/customization-import-error.png)

As with **Copy from**, only the tabs you can edit are imported; the rest stay as they were. **Import configuration** only appears if you can save.

> When the bar does not have enough room, **Copy from**, **Refresh** and **Import / Export** move to the **More actions** menu.
>
> ![More actions menu on a narrow screen](./assets/customization-more-actions.png)
