# Interactive Decision Tree

Turn a plain XML file into a click-through flowchart. Edit trees in the browser with a PHP editor. No database.

**[Try the live demo](https://emaag.github.io/interactive-decision-tree/showTree.html?0003)**

![A decision tree asking a question with five numbered answers](docs/screenshot.png)

## Quick start

With Docker:

```console
git clone https://github.com/emaag/interactive-decision-tree.git
cd interactive-decision-tree
docker compose up --build
```

Then open `http://localhost:8080`.

Without Docker, point any web server with PHP 7.4+ at the folder, make `xml/` writable (`chmod 755 xml/`), and open `editTree.php`.

## Usage

### Creating a Decision Tree

1. Navigate to `editTree.php` in your browser.
2. Click "Create New Decision Tree".
3. Add questions and decision paths using the visual editor.
4. Save your decision tree (stored as XML in the `xml/` directory).

### Viewing a Decision Tree

1. Navigate to `index.php` to see a list of all available trees.
2. Click **View** next to any tree to open it in the interactive viewer.

### Setting an Editor Password

By default the editor is unprotected. To require a password:

```console
php -r "echo password_hash('yourpassword', PASSWORD_BCRYPT);"
```

Paste the output into `config.php`:

```php
define( 'EDITOR_PASSWORD_HASH', '$2y$10$...' );
```

### Example XML Structure

```xml
<?xml version="1.0"?>
<tree>
  <title>My Decision Tree</title>
  <description>A short description</description>
  <branch id="1">
    <content>What is your question?</content>
    <fork target="1.1">Answer A</fork>
    <fork target="1.2">Answer B</fork>
  </branch>
  <branch id="1.1">
    <content>You chose A. Another question?</content>
    <fork target="1.1.1">Yes</fork>
    <fork target="1.1.2">No</fork>
  </branch>
  <!-- Branch id="1.2" etc. -->
</tree>
```

<details>
<summary>Project layout</summary>

```
interactive-decision-tree/
├── xml/                  # Decision tree XML files (needs write permission)
├── css/                  # Stylesheets
├── js/                   # JavaScript files
├── index.php             # Public listing of all trees
├── showTree.html         # Interactive viewer for a single tree
├── editTree.php          # Editor for creating/editing trees (password-protected)
├── login.php             # Editor login page
├── logout.php            # Editor logout
├── config.php            # App configuration (password hash)
├── class.decisiontree.php  # DecisionTree and Branch classes
├── inc.general.php       # Shared functions and session/auth helpers
├── Dockerfile            # Docker image definition
├── docker-compose.yml    # Docker Compose setup
├── LICENSE               # MIT License
└── README.md             # This file
```

</details>

## Contributing

Pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE.md)
