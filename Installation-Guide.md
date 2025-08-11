# Installation Guide

There are several ways to install the Raffle Winner Spinner Chrome Extension.

## Method 1: From GitHub Release (Recommended)

### Step 1: Download the Extension

1. Go to the [Latest Release](https://github.com/CodingButter/raffle-spinner/releases/latest)
2. Download `raffle-spinner-extension.zip` from the Assets section
3. Extract the ZIP file to a folder on your computer

### Step 2: Load in Chrome

1. Open Chrome browser
2. Navigate to `chrome://extensions/`
3. Enable **Developer mode** (toggle in top right)
4. Click **Load unpacked**
5. Select the extracted folder
6. The extension is now installed!

## Method 2: From Source Code

### Prerequisites

- Node.js >= 20.0.0
- pnpm >= 9.0.0
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/CodingButter/raffle-spinner.git
cd raffle-spinner
```

### Step 2: Install Dependencies

```bash
pnpm install
```

### Step 3: Build the Extension

```bash
pnpm build
```

### Step 4: Load in Chrome

1. Open Chrome browser
2. Navigate to `chrome://extensions/`
3. Enable **Developer mode**
4. Click **Load unpacked**
5. Navigate to `apps/extension/dist` folder
6. Select this folder
7. The extension is now installed!

## Method 3: Chrome Web Store (Coming Soon)

Once approved, you'll be able to install directly from the Chrome Web Store.

## Verifying Installation

After installation, you should see:

1. **Extension Icon**: The Raffle Spinner icon in your Chrome toolbar
2. **Options Page**: Right-click the icon → Options
3. **Side Panel**: Click the icon → Open spinner

## Permissions

The extension requires the following permissions:

| Permission | Purpose |
|------------|---------|
| `storage` | Save competitions and settings locally |
| `sidePanel` | Display the spinner wheel interface |

## Updating the Extension

### From GitHub Release

1. Download the latest release
2. Extract the new version
3. Go to `chrome://extensions/`
4. Click the refresh icon on the extension card
5. Or remove and re-add the extension

### From Source

1. Pull the latest changes:
   ```bash
   git pull origin main
   ```
2. Rebuild:
   ```bash
   pnpm install
   pnpm build
   ```
3. Go to `chrome://extensions/`
4. Click the refresh icon on the extension card

## Troubleshooting

### Extension Not Loading

- Ensure Developer mode is enabled
- Check that all files were extracted properly
- Try restarting Chrome

### Build Errors (From Source)

- Ensure Node.js version is >= 20.0.0
- Run `pnpm install` to update dependencies
- Clear the build cache: `pnpm clean && pnpm build`

### Icon Not Showing

- Check if the extension is enabled
- Try pinning the extension to the toolbar
- Restart Chrome

## Uninstalling

1. Go to `chrome://extensions/`
2. Find Raffle Winner Spinner
3. Click **Remove**
4. Confirm removal

## Next Steps

- [[Quick Start]] - Learn how to use the extension
- [[CSV Format Guide]] - Prepare your data
- [[Managing Competitions]] - Create your first raffle

---

*Need help? Check our [[Troubleshooting]] guide or [open an issue](https://github.com/CodingButter/raffle-spinner/issues).*