# Contributing to the Wiki

The odinnordico.github.io wiki is maintained as a Git submodule, which allows for version control and collaborative editing of documentation.

## Wiki Structure

The wiki is a separate Git repository that is linked to the main project as a submodule located at `wiki/`. This approach provides:

- **Version Control**: All wiki changes are tracked independently
- **Easy Updates**: Contributors can submit pull requests to improve documentation
- **Synchronization**: The wiki stays in sync with the project development

## For Users: Cloning the Repository with Wiki

When cloning the repository, you need to initialize and update the submodules to get the wiki content:

```bash
# Clone the repository with all submodules
git clone --recurse-submodules https://github.com/odinnordico/odinnordico.github.io.git

# Or if you already cloned the repository, initialize the submodules
cd odinnordico.github.io
git submodule init
git submodule update
```

## For Contributors: Making Wiki Changes

### Setting Up for Wiki Contributions

1. **Clone with submodules** (if you haven't already):
   ```bash
   git clone --recurse-submodules https://github.com/odinnordico/odinnordico.github.io.git
   cd odinnordico.github.io
   ```

2. **Navigate to the wiki directory**:
   ```bash
   cd wiki
   ```

### Making Changes

1. **Create or edit wiki pages**:
   ```bash
   # Edit existing page
   vim Installation.md
   
   # Create new page
   touch New-Feature-Guide.md
   ```

2. **Commit your changes** (from within the `wiki/` directory):
   ```bash
   git add .
   git commit -m "docs: update installation instructions"
   ```

3. **Push changes to the wiki repository**:
   ```bash
   git push origin master
   ```

4. **Update the main repository** to reference the new wiki commit:
   ```bash
   # Go back to the main repository root
   cd ..
   
   # Stage the submodule update
   git add wiki
   git commit -m "chore: update wiki submodule"
   git push origin main
   ```

### Updating Your Local Wiki

If other contributors have updated the wiki, you can pull the latest changes:

```bash
# From the main repository root
git submodule update --remote wiki

# Or from within the wiki directory
cd wiki
git pull origin master
```

## Wiki Pages Organization

The wiki is organized into the following pages:

- **[Home](Home)**: Overview and navigation
- **[Installation](Installation)**: Installation instructions
- **[Getting Started](Getting-Started)**: Quick start guide
- **[Configuration](Configuration)**: CLI flags and configuration files
- **[Data Structure](Data-Structure)**: YAML data file reference
- **[Templates & Customization](Templates-and-Customization)**: Theme and template guide
- **[Assets Management](Assets-Management)**: Managing static assets
- **[Multi-language Support](Multi-language-Support)**: Internationalization guide
- **[Development](Development)**: Development and architecture overview
- **[Third Party Libraries](Third-Party-Libraries)**: Dependencies documentation
- **[Troubleshooting](Troubleshooting)**: Common issues and solutions

## Best Practices

1. **Keep pages focused**: Each page should cover a single topic or feature
2. **Use clear headings**: Organize content with descriptive headers
3. **Include examples**: Provide code snippets and practical examples
4. **Link between pages**: Use internal links to connect related topics
5. **Test your changes**: Ensure all code examples work as expected
6. **Follow markdown conventions**: Use standard GitHub Flavored Markdown

## Markdown Guidelines

- Use code blocks with language specification for syntax highlighting
- Include command examples with comments explaining what they do
- Use tables for structured data (e.g., CLI flags)
- Add alerts for important notes using `> [!NOTE]`, `> [!WARNING]`, etc.
- Include screenshots or diagrams where helpful

## Getting Help

If you have questions about contributing to the wiki:

- 💬 Ask in [GitHub Discussions](https://github.com/odinnordico/odinnordico.github.io/discussions)
- 🐛 Report documentation issues in [GitHub Issues](https://github.com/odinnordico/odinnordico.github.io/issues)
- 📧 Email: [odin.nordico90@gmail.com](mailto:odin.nordico90@gmail.com)
