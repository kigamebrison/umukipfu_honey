# UMUKIPFU HONEY

**Forest honey from Nyungwe, Rwanda**

A single-page website presenting UMUKIPFU HONEY — a rare forest honey whose harvest depends on the flowering of the *Umukipfu* liana in Rwanda’s Nyungwe landscape.

---

## About

UMUKIPFU is not produced on a fixed schedule. When the forest liana flowers and conditions align, bees forage and a limited harvest becomes possible. The site tells the story of:

- The flowering and the forest
- The origin in the Nyungwe region
- The beekeepers and their patient work
- The honey itself and the current harvest
- Its appearance in a Swiss SRF documentary

The current harvest is available in Switzerland through the sales partner [Honigkönig](https://www.honigkoenig.ch/deutsch/herkunft/ruanda.php).

---

## Live preview

Open `index.html` in any modern browser. No build step or server is required — everything (styles, scripts, images) is self-contained in a single file.

```bash
# Optional: serve locally
npx serve .
# or
python3 -m http.server 8000
```

Then visit `http://localhost:8000` (or the port shown by the tool you used).

---

## Language support

The page includes English and German. Language preference is stored in `localStorage` and can be switched via the language toggle in the navigation.

---

## Structure

```
umukipfu-honey/
├── index.html      # Complete self-contained website
├── README.md       # This file
├── LICENSE         # MIT License
└── .gitignore
```

All assets (including the hero image) are embedded. The HTML remains intentionally hard-coded and single-file for simplicity and portability.

---

## Credits

- Product & story: UMUKIPFU HONEY
- Swiss distribution: Honigkönig
- Featured in: SRF (Swiss public television)

---

## License

This project is released under the [MIT License](LICENSE).  
Content and brand assets related to UMUKIPFU HONEY remain the property of their respective owners.
