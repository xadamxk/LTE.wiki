## Notes for publishing extensions:

- **Chrome**
   - Encode manifest.json as UTF-8
   - ZIP folder
   - Upload to Chrome Store Dev Portal

- **FireFox**
   - Encode manifest.json as ANSI
   - ZIP/ Pack folder using `web-ext build -s`
   - Sign packed extension using AMO
   - Update updates.json with version & link