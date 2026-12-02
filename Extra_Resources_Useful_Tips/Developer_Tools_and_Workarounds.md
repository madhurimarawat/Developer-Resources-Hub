# 💻 Developer Tools & Workarounds

A collection of useful coding shortcuts, editor tricks, regex techniques, and practical workarounds to make everyday development tasks easier.

## 1. VS Code: Automatically Add `title` Attributes to HTML Images Using Regex

When working with HTML image tags, you may already have `alt` attributes but want to add matching `title` attributes to display additional information when users hover over an image.

Instead of manually editing every image tag, you can use **Find and Replace with Regular Expressions** in Visual Studio Code.

### Before

```html
<img src="image.svg" height="40" alt="JavaScript">
```

### After

```html
<img src="image.svg" height="40" title="JavaScript" alt="JavaScript">
```

### How to Do It in VS Code

1. Open your HTML or Markdown file in **Visual Studio Code**.
2. Press `Ctrl + H` to open Find and Replace.
3. Enable **Use Regular Expression** by clicking the `.*` icon.
4. Enter the following expressions:

**Find:**

```regex
alt="([^"]*)"
```

**Replace:**

```text
title="$1" alt="$1"
```

5. Click **Replace All**.

> [!TIP]
> This technique is especially useful when working with multiple technology icons, badges, or image links in a README file. You can update many attributes at once instead of editing them individually.

### How Does This Regex Work?

| Expression | Purpose |
|---|---|
| `alt=` | Finds the `alt` attribute. |
| `"` | Matches the opening quotation mark. |
| `([^"]*)` | Captures the text inside the quotation marks. |
| `$1` | Reuses the captured text in the replacement. |

For example, if the original attribute is:

```html
alt="Python"
```

The replacement becomes:

```html
title="Python" alt="Python"
```

> [!NOTE]
> The `alt` attribute provides alternative text for accessibility, while `title` can provide additional information on hover. A `title` attribute is optional and does not replace meaningful `alt` text.

> [!WARNING]
> The replacement adds a new `title` attribute to every matching `alt` attribute, even if the image already has a `title`. Use it only when the targeted image tags don't already contain one, or review the matches before using Replace All.

### When Is This Useful?

- Updating multiple HTML image tags at once.
- Adding hover descriptions to programming language icons.
- Maintaining consistent attributes across GitHub README files.
- Performing repetitive HTML edits quickly using VS Code regex.

**Useful Resource:** [Regex Search and Replace with VS Code - DEV Community](https://dev.to/scooperdev/regex-search-and-replace-with-vs-code-4911)
