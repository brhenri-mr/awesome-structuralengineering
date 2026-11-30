# Contribution Guidelines

Thanks for helping improve **Awesome Structural Engineering**! Please follow these rules when suggesting a resource.

## What belongs here

- Libraries, software and tools that are useful for structural engineering (analysis, design, sections, materials, reliability, BIM, calculation reports, etc.).
- Open-source projects are preferred. Free browser tools that are not open-source go in the **Web Tools** section.
- The project must be working and reasonably maintained. Projects with no updates for 2+ years are marked with 💤 and may be removed.

## How to add an entry

1. Search the list first to avoid duplicates.
2. Add the entry to the most suitable section. If no section fits, propose a new one and add it to **Contents**.
3. Use this format, on a single line:

   ```markdown
   - [Project Name](https://link-to-project) - Short description of what it does. 🐍
   ```

   - The description starts with a capital letter, ends with a period and does not repeat the project name.
   - Add the icons from the legend at the end of the line (language, browser, desktop, Excel, restricted license).
   - Optionally, add supported standards and features as a nested list:

   ```markdown
   - [Project Name](https://link-to-project) - Short description of what it does. 🐍
     - Standards: EN 1992-1-1
     - [x] Biaxial bending
     - [ ] Material database
   ```

4. Link directly to the project repository or official page, without tracking parameters.
5. Write descriptions in English, without marketing language.
6. Add one resource per pull request, with a short explanation of why it is useful.

Every pull request is checked automatically by [awesome-lint](https://github.com/sindresorhus/awesome-lint) and a link checker. You can run the linter locally with `npx awesome-lint`.
