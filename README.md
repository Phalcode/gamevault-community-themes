# GameVault Community Themes

Welcome to the GameVault Community Themes repository, where the gaming community comes together to share their creativity. Dive into a collection of themes crafted by fellow enthusiasts to personalize your GameVault environment.

## About

GameVault Community Themes is a collection of themes contributed by GameVault enthusiasts. Whether you prefer sleek minimalist or vibrant and colorful designs, you will find a theme that suits your style here.

## Folder layout

- `v1/` contains legacy GameVault 1 XAML themes. They are not compatible with GameVault 2.
- `v2/` contains GameVault 2 `.gvtheme` themes, the template and the index used by the client.

## How to install themes

The easiest way is to open **Settings -> Appearance -> Community themes** in GameVault 2 and use **Manage** to browse the `v2` themes directly. You can also download a `.gvtheme` file and import it from the same dialog.

GameVault 1 themes are installed from the `v1` folder; see the [GameVault Docs](https://gamevau.lt/docs/gamevault-plus/themes).

## How to contribute a GameVault 2 theme

1. **Fork the repository**: start by forking this repository to your GitHub account.
2. **Copy the template**: duplicate `v2/_template.gvtheme` and give it a short kebab-case name such as `ocean-light.gvtheme`.
3. **Customize your theme**: edit the file in any text editor. Comments are supported, colours use normal RGB hex values such as `#6d7cff`, and the six base colours plus a name are required.
4. **Test your theme**: import it in GameVault 2 under **Settings -> Appearance -> Community themes**.
5. **Add it to the index**: add the file name to the `themes` array in `v2/index.json`.
6. **Submit your theme**: open a pull request. We will review it and make it available in the client.

Keep the template comments if they help; they are ignored by the app. Themes only change colours and cannot execute code, load remote content or alter the layout.

## Guidelines

To ensure consistency and quality across our themes, please adhere to the following guidelines:

- **Originality**: create themes that are unique and avoid plagiarizing existing designs.
- **Compatibility**: ensure your theme is compatible with the GameVault platform and follows any specified guidelines.
- **Contrast**: pick text and accent colours with enough contrast to keep the interface readable.
- **Copyright**: respect copyright laws and avoid using copyrighted material without proper authorization.

## Schema versions and their supported features

### Version 1 (GameVault 1, legacy)

- XAML themes in the `v1` folder.
- Supports changing colours of the application.

### Version 2 (GameVault 2)

- TOML `.gvtheme` files in the `v2` folder.
- Schema version 1 for the theme file itself.
- Supports the six base colours, optional status colours and an optional on-accent colour.
- Downloaded and managed by GameVault 2 through `v2/index.json`.

## License

This repository is licensed under the [UNLICENSE](LICENSE). By contributing your themes, you agree to make them available under this license.
