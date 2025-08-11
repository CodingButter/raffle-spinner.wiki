# Quick Start Guide

Get your first raffle running in under 5 minutes!

## Step 1: Prepare Your Data 📊

Create a CSV file with participant information:

```csv
Name,Ticket Number,Email
John Doe,12345,john@example.com
Jane Smith,67890,jane@example.com
Bob Johnson,11111,bob@example.com
Alice Williams,22222,alice@example.com
```

**Requirements:**
- Must have headers in the first row
- Minimum 2 columns (Name and Ticket Number)
- Email is optional

## Step 2: Open the Extension 🎯

1. Click the **Raffle Spinner icon** in your Chrome toolbar
2. Select **Options** from the menu

![Extension Menu](https://via.placeholder.com/400x200?text=Extension+Menu)

## Step 3: Upload Your CSV 📤

1. Click the **Upload CSV** button
2. Select your prepared CSV file
3. The extension will automatically detect columns

![CSV Upload](https://via.placeholder.com/600x400?text=CSV+Upload+Interface)

### Column Mapping

The extension intelligently detects:
- **Name columns**: "name", "participant", "customer", etc.
- **Ticket columns**: "ticket", "number", "entry", "code", etc.
- **Email columns**: "email", "mail", "contact", etc.

If needed, manually adjust the mapping using the dropdowns.

## Step 4: Create a Competition 🏆

1. Enter a **Competition Name** (e.g., "Summer Raffle 2025")
2. Review the participant count and duplicate detection
3. Click **Create Competition**

![Create Competition](https://via.placeholder.com/600x300?text=Create+Competition)

## Step 5: Open the Spinner 🎡

1. Click the extension icon again
2. Select **Open Spinner** (opens in side panel)
3. Your competition will be loaded automatically

## Step 6: Spin to Win! 🎉

1. Click the **SPIN** button
2. Watch the wheel spin with realistic physics
3. The winner is displayed when the wheel stops
4. Click **SPIN** again for another winner

![Spinner Wheel](https://via.placeholder.com/500x500?text=Spinning+Wheel)

## Features During Spinning

### Winner Display
- Shows winner's name
- Displays ticket number
- Timestamp of selection
- Option to remove winner from future spins

### Session Tracking
- All winners are saved in the current session
- View winner history
- Export results as CSV

### Controls
- **Spin Duration**: Adjust in settings (3-10 seconds)
- **Sound Effects**: Toggle on/off (coming soon)
- **Auto-remove Winners**: Prevent duplicate wins

## Tips for Best Experience

### Large Raffles (1000+ participants)
1. Use the search feature to find specific participants
2. Enable "Auto-remove winners" for multiple prizes
3. Export results after each session

### Multiple Competitions
- Switch between competitions using the dropdown
- Each competition maintains its own winner history
- Archive old competitions to keep the list clean

### Data Management
- Competitions are saved locally in Chrome
- Export your data regularly for backup
- Clear old competitions to save storage space

## Common Workflows

### Single Prize Raffle
1. Upload CSV
2. Create competition
3. Spin once
4. Announce winner

### Multiple Prize Raffle
1. Upload CSV
2. Create competition
3. Enable "Auto-remove winners"
4. Spin for each prize
5. Export all winners

### Daily Raffle
1. Create competitions with date names
2. Upload daily participant list
3. Spin at scheduled time
4. Archive after completion

## Keyboard Shortcuts (Coming Soon)

- `Space`: Start spin
- `Ctrl+N`: New competition
- `Ctrl+O`: Upload CSV
- `Ctrl+E`: Export results

## Next Steps

- [[CSV Format Guide]] - Advanced CSV formatting
- [[Managing Competitions]] - Competition management features
- [[Spinner Controls]] - Advanced spinner options
- [[Troubleshooting]] - Solve common issues

## Quick Tips

✅ **DO:**
- Test with a small CSV first
- Keep backups of your data
- Use descriptive competition names
- Check for duplicate tickets

❌ **DON'T:**
- Upload files larger than 10MB
- Use special characters in ticket numbers
- Close the extension during a spin
- Forget to export important results

---

*Ready for more? Check out [[Managing Competitions]] for advanced features!*