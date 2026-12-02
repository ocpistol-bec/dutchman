### History

- Inventor sheet-metal parts now convert to an editable SolidCraft sheet-metal history: attached plates, flanges, bends, and unchanged corners map to their neutral history positions instead of stopping the history at the imported shape, which is labeled after the first feature it skips.
- Sheet-metal fillets now prove against the shortest history they need; when one cannot be proved it drops only itself from the editable history, so the features mapped after it stay.
- Corners with tear or open relief treatments stay in the history instead of falling back to the imported geometry, rectangular patterns that store their total extent keep their derived spacing, and faces a part adds back as its own thickness join the history as extrudes.
