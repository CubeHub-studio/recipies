# Recipe Collection

A small, Markdown-powered recipe catalogue hosted with **GitHub Pages**.

- **Recipe website:** https://cubehub-studio.github.io/recipies/
- **Repository:** https://github.com/CubeHub-studio/recipies
- **Main branch:** `main`
- **Site entry point:** `index.html`

The website scans the repository for recipe folders, reads each folder's `metadata.json`, and displays its `README.md` when selected. You do not need to edit `index.html` when adding a normal recipe.

## Add a recipe

Create a new folder in the repository. The folder name can be any URL-friendly name; for example:

```text
blueberry-pancakes/
├── metadata.json
└── README.md
```

### 1. Create `metadata.json`

The file must contain valid JSON and two required string properties: `name` and `category`. Both must be non-empty. `category` must be one of the supported values below.

```json
{
  "name": "Blueberry Pancakes",
  "category": "breakfast"
}
```

The index uses `name` as the displayed title and `category` for category labels and filtering. Each recipe also receives a namespaced ID in the format `category:folder-id`, such as `salad:apple-coleslaw`. The folder name remains `apple-coleslaw`; the category prefix is used in recipe IDs and shared links. Recipes with missing or unsupported categories are skipped.

Supported lowercase categories: `breakfast`, `main`, `pasta`, `soup`, `salad`, `side`, `snack`, `dessert`, and `drink`.

### 2. Create `README.md`

This is the recipe page shown when someone clicks its entry. Write it in Markdown.

```md
# Blueberry Pancakes

A fluffy breakfast with fresh blueberries.

## Ingredients

- 1 cup flour
- 1 tablespoon sugar
- 1 teaspoon baking powder
- ¾ cup milk
- 1 egg
- ½ cup blueberries

## Instructions

1. Mix the dry ingredients in a bowl.
2. Whisk in the milk and egg.
3. Fold in the blueberries.
4. Cook small portions in a lightly greased pan over medium heat until cooked through, turning once.

**Serving suggestion:** Add fruit or maple syrup.

> Makes about 6 small pancakes.
```

The example above is only a formatting example. Use your own recipe content.

## Markdown formatting

The recipe viewer uses [Marked](https://marked.js.org/) to render Markdown with GitHub-Flavoured Markdown support, then [DOMPurify](https://github.com/cure53/DOMPurify) to sanitize the rendered HTML.

Common formatting:

| Markdown | Result |
| --- | --- |
| `# Heading` | Main heading |
| `## Heading` | Section heading |
| `**bold**` | **bold** |
| `*italic*` | *italic* |
| `- Item` | Bulleted list |
| `1. Step` | Numbered list |
| `[Text](https://example.com)` | Link |
| `![Alt text](photo.jpg)` | Image |
| `> Note` | Blockquote |
| `\`\`\`code\`\`\`` | Code block |

You can also use Markdown tables, horizontal rules (`---`), inline code, and other GitHub-Flavoured Markdown features.

### Images and links

You may add image files inside the recipe folder:

```text
blueberry-pancakes/
├── metadata.json
├── README.md
└── pancake-photo.jpg
```

Then reference the image from `README.md` using a relative path:

```md
![Blueberry pancakes](pancake-photo.jpg)
```

Relative images are loaded from the repository's raw file hosting. Relative links are opened as files on GitHub. Absolute external links (such as `https://example.com`) remain external links.

## How the index works

The root `index.html` is the website application. In broad terms, it:

1. Requests the recursive file tree for the `main` branch from the GitHub API.
2. Finds folders containing a `metadata.json` file.
3. Reads each metadata file and requires a non-empty `name` and supported `category`.
4. Sorts recipe names alphabetically and displays them as cards.
5. Provides search and category filtering.\n6. Builds each recipe ID as `category:folder-id` (for example, `salad:apple-coleslaw`) and uses that ID in shareable recipe URLs.
6. Fetches the selected folder's `README.md` and renders its Markdown.
7. Provides a refresh button to scan the repository again.

The index expects the repository to be publicly readable. It uses the GitHub API and raw GitHub file URLs, so API availability and rate limits can affect loading. The Markdown renderer and sanitizer are loaded from public CDNs, which means the browser also needs an internet connection.

## GitHub Pages site

GitHub Pages hosts the static website. For this repository, the intended publishing configuration is:

- **Source:** Deploy from a branch
- **Branch:** `main`
- **Folder:** `/(root)`

To check or change it, open **Settings → Pages → Build and deployment** in the repository. Select the source, branch, and folder above, then save. GitHub Pages publishes the root `index.html`; this root `README.md` is repository documentation and does not replace the website entry point.

When files are committed to the configured publishing branch, GitHub Pages automatically starts a deployment. It may take a short while for the live site to show the latest version. Check the repository's **Actions** tab for the Pages build and deployment status if the site does not update.

For official details, see [Configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) and [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

## Troubleshooting

- **A recipe is missing:** Check that its folder contains both files and that metadata has a valid `name` and supported `category`.
- **A recipe card has the wrong title:** Check that `metadata.json` is valid JSON, `name` is non-empty, and `category` is a supported lowercase value.
- **A recipe opens with an error:** Confirm that the file is named exactly `README.md` (capitalization matters) and is committed to `main`.
- **An image is broken:** Check the filename, capitalization, and relative path in the Markdown image link.
- **The index will not load:** Check the repository's public visibility, your internet connection, and GitHub API availability or rate limits.
- **The live site has not changed:** Check the Pages deployment in the **Actions** tab, then refresh the website after deployment finishes.

## Contributing

To add a recipe, commit its folder with the two required files. Keep recipe instructions clear, use ordinary food-safe ingredients, and include any relevant cooking temperatures or doneness checks.

---

*Recipe pages are community-maintained Markdown files. The index discovers them automatically; the recipe folder structure and required metadata format are documented above.*
