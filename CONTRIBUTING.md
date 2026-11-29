# 🤝 Contributing

Hello! Thanks for taking the time to contribute to **Developer Resources Hub** 🌸

Contributions of all kinds are welcome! Whether you're fixing a typo, improving documentation, adding useful resources, or suggesting new categories, your help makes this collection more valuable for everyone.

You can contribute your own projects, favorite tools, useful websites, creative workarounds, helpful discoveries, or other resources that could benefit fellow developers.

> [!TIP]
> You don't need to create something yourself to contribute! Feel free to share projects, tools, or resources created by other developers or community members, even on their behalf. Just include the original link and give proper credit to the creators.

## 🌟 Ways to Contribute

You can contribute by:

- 📝 **Fixing errors:** Correct typos, spelling, grammar, broken links, or formatting issues.
- 📚 **Adding resources:** Share useful websites, tools, GitHub repositories, tutorials, courses, books, and developer resources.
- 🚀 **Sharing your own work:** Add your personal projects, open-source contributions, websites, apps, or other creations.
- 💖 **Sharing your favorites:** Recommend tools, websites, libraries, extensions, and resources you personally enjoy using.
- 🛠️ **Sharing workarounds and tips:** Contribute clever solutions, productivity tricks, alternative tools, and useful approaches you've discovered.
- 🤝 **Contributing on someone else's behalf:** Share a useful project, tool, or resource created by another developer, friend, or community member. Please give appropriate credit and link to the original source.
- 🗂️ **Improving organization:** Suggest better categories, subcategories, and navigation.
- 💡 **Sharing ideas:** Suggest improvements or request new resource categories.
- ⭐ **Supporting the project:** [Star this repository](https://github.com/madhurimarawat/Developer-Resources-Hub/stargazers) to show your support!
- 💬 **Starting a discussion:** [Open an issue](https://github.com/madhurimarawat/Developer-Resources-Hub/issues) or [start a discussion](https://github.com/madhurimarawat/Developer-Resources-Hub/discussions).
- 🔃 **Submitting changes:** Create a pull request with your improvements.

> [!NOTE]
> You can contribute even if you aren't sure where something belongs. Open an [issue](https://github.com/madhurimarawat/Developer-Resources-Hub/issues) with your suggestion, and we can figure out the best place for it together.

---

## 📌 Contribution Guidelines

Please follow these guidelines to keep the repository organized, consistent, and easy to navigate.

### 1. 🔤 Maintain Alphabetical Order (A–Z)

- Keep all main section headings and categories sorted alphabetically (A–Z).
- Arrange subheadings within their respective sections alphabetically.
- Sort resource entries and lists alphabetically wherever applicable.
- Maintain alphabetical order when adding new categories, subcategories, or resources.
- Use the resource or tool name for sorting rather than its emoji.

> [!IMPORTANT]
> **Alphabetical order applies to the entire repository structure:** main headings, subheadings, table of contents, navigation table, and resource lists. Please preserve this order when making changes.

### 2. 🧭 Update All Navigation Sections

Whenever you add a new main category, make sure to update all relevant navigation elements.

- **Explore Developer Resources Table:** Add a new table entry with an appropriate icon, image, and anchor link.
- **Table of Contents:** Add a corresponding Markdown list entry using the correct heading anchor.
- **Section Heading:** Add the appropriate heading and matching HTML anchor ID.
- **Subcategories:** Include relevant subheadings in the Table of Contents and organize them alphabetically.

> [!TIP]
> Follow the existing HTML table format and Markdown list format to maintain a consistent appearance throughout the README.

### 3. 🖼️ Add a New Table Entry

When adding a new main category, include an entry in the **Explore Developer Resources** navigation table.

Use this HTML template:

```html
<td align="center" width="120">
  <a href="#your-section-anchor">
    <img src="YOUR-IMAGE-URL" width="45" height="45" alt="Category Name">
    <br>🧩 Category Name
  </a>
</td>
```

- Use a relevant, accessible image or icon.
- Keep image dimensions at `45 × 45` pixels.
- Use a meaningful `alt` attribute.
- Maintain the existing table structure of **6 entries per row**.
- Place the new entry in the appropriate alphabetical position.

> [!NOTE]
> If a row contains fewer than six entries, leave the remaining cells empty rather than adding unrelated entries or changing the alphabetical order.

### 4. 🔗 Add a Table of Contents Entry

Add a corresponding Markdown link under the `📌 Table of Contents` section.

Use this format:

```markdown
- [🧩 Category Name](#your-section-anchor)
```

For example:

```markdown
- [📊 GitHub Year in Review](#-github-year-in-review)
```

- Use the same heading text and anchor as the actual section.
- Keep main categories alphabetically sorted.
- Place subcategory links underneath their respective parent categories with consistent indentation.

### 5. 📝 Add a New Resource Section

Every new main category should have a matching HTML anchor and Markdown heading.

Use this format:

```markdown
<a id="your-section-anchor"></a>
## 🧩 Category Name

Briefly describe what visitors can discover in this section.

### 🌐 Subcategory Name

- **[Resource Name](https://example.com/)**: A short and useful description of the resource.
```

- Use descriptive headings and subheadings.
- Add a short introduction when it helps explain the section.
- Include relevant emojis to make the README easier to scan.
- Keep resource names bold and linked.
- Provide concise, informative descriptions.
- Organize resource entries alphabetically within each applicable list.

### 6. 📚 Resource Quality Guidelines

Please ensure that submitted resources are:

- **Relevant:** Related to the category in which they are added.
- **Useful:** Offer genuine learning, development, productivity, or reference value.
- **Accessible:** Link to the correct website, repository, documentation, or resource.
- **Descriptive:** Include a short explanation of what the resource offers.
- **Non-duplicated:** Check whether the resource already exists before adding it.
- **Credited:** When sharing someone else's project or resource, link to the original source and acknowledge its creator where possible.
- **Appropriate:** Avoid spam, misleading websites, malicious links, and unrelated promotional content.

> [!CAUTION]
> Please verify links before submitting your changes. Avoid adding broken, suspicious, unsafe, or duplicate resources. Do not include private information, credentials, API keys, or confidential data. Only share resources that are publicly accessible or that you have permission to share.

### 7. 🎨 Maintain Consistent Formatting

- Follow the existing Markdown and HTML formatting conventions.
- Use consistent heading levels (`##` for main sections and `###` for subcategories).
- Preserve existing anchor IDs unless there is a valid reason to change them.
- Use meaningful link text instead of raw URLs.
- Keep descriptions clear, concise, and easy to understand.
- Avoid unnecessary formatting changes to unrelated sections.

> [!TIP]
> Before submitting a pull request, preview your README on GitHub to check heading anchors, table alignment, images, links, and Markdown formatting.

---

## 🛠️ How to Contribute

Ready to contribute? Follow these steps:

1. 🍴 **Fork the repository:** [Fork Developer Resources Hub](https://github.com/madhurimarawat/Developer-Resources-Hub/fork).
2. 🌿 **Create a new branch:**
   ```bash
   git checkout -b my-feature
   ```
3. 💻 **Make your changes:** Add or update resources in the appropriate section while following the contribution guidelines.
4. ✅ **Commit your changes:**
   ```bash
   git add .
   git commit -m "Add: Description of changes"
   ```
5. 📤 **Push your branch:**
   ```bash
   git push origin my-feature
   ```
6. 🔁 **Open a Pull Request:** [Create a Pull Request](https://github.com/madhurimarawat/Developer-Resources-Hub/compare) and briefly describe your changes.

---

## 💖 Final Checklist

Before submitting your pull request, make sure you have completed the following:

- [ ] Checked for duplicate resources.
- [ ] Verified that all links work.
- [ ] Added useful descriptions for new resources.
- [ ] Given proper credit when sharing someone else's work.
- [ ] Maintained alphabetical order (A–Z).
- [ ] Updated the Explore Developer Resources table, if adding a main category.
- [ ] Updated the Table of Contents, including relevant subcategories.
- [ ] Added the correct HTML anchor and section heading.
- [ ] Followed the existing Markdown and HTML formatting.
- [ ] Previewed the README to check the final appearance.

<div align="center">

### 🌸 Thank You for Contributing!

Every resource, project, favorite tool, workaround, correction, and suggestion helps make this collection better for the developer community.
**Let's learn, share, and build something helpful together!** 💖

</div>
