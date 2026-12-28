# Pager add-ons

Color themes, streak icons, word lists, templates, reminders and small tools for [Pager](https://github.com/Soundcheck-Labs/pager), a writing studio. Everything in [`addons/`](addons) appears in Pager under **Add-ons**.

## Add yours

1. Make a `pager.yaml`. In Pager, **Save a copy to share** writes one for you. The format is in [spec.md](spec.md).
2. Put it in a new folder, `addons/your-addon-name/`, with a `listing.yaml` that says which license you're sharing it under:

   ```yaml
   listing: 1
   license: CC-BY-4.0
   ```
3. Open a pull request.

Most add-ons are plain data. One can also include a small [script](spec.md#scripts), such as [Spotify](addons/spotify/pager.yaml). Scripts can't see a book or go online, run only after the writer allows them, and are read line by line before they're listed here.

Please share only work that's yours to share.

## License

The specification and the add-ons made by Pager are under [CC BY 4.0](LICENSE): use and change them freely, and credit "Pager". Other add-ons are under the license named in their `listing.yaml`.
