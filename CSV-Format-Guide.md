# CSV Format Guide

This guide covers everything you need to know about preparing CSV files for the Raffle Winner Spinner.

## Basic Format

### Minimum Requirements

```csv
Name,Ticket
John Doe,12345
Jane Smith,67890
```

- **Headers required**: First row must contain column headers
- **Minimum columns**: 2 (Name and Ticket Number)
- **Encoding**: UTF-8 recommended

## Supported Column Names

The extension automatically detects these column variations:

### Name Columns
- `Name`
- `Full Name`
- `Participant`
- `Customer`
- `Winner`
- `Person`
- `Attendee`
- `Member`

### Ticket Columns
- `Ticket`
- `Ticket Number`
- `Number`
- `Entry`
- `Entry Number`
- `Raffle Number`
- `Code`
- `ID`

### Email Columns (Optional)
- `Email`
- `Email Address`
- `Mail`
- `Contact`
- `Contact Email`

## Examples

### Simple Raffle

```csv
Name,Ticket
Alice Johnson,001
Bob Smith,002
Charlie Brown,003
```

### With Email Addresses

```csv
Full Name,Entry Number,Email Address
Alice Johnson,R-2024-001,alice@example.com
Bob Smith,R-2024-002,bob@example.com
Charlie Brown,R-2024-003,charlie@example.com
```

### Multiple Ticket Entries

```csv
Customer Name,Ticket Code,Contact Email
John Doe,TK-1001,john@example.com
John Doe,TK-1002,john@example.com
Jane Smith,TK-2001,jane@example.com
```

**Note**: Multiple entries for the same person are supported. Each ticket is a separate entry in the wheel.

## Advanced Formats

### With Additional Data

```csv
Name,Ticket,Email,Phone,Purchase Date,Amount
Alice Johnson,5001,alice@example.com,555-0001,2024-01-15,$50
Bob Smith,5002,bob@example.com,555-0002,2024-01-16,$75
```

**Note**: Additional columns are preserved but not used by the spinner.

### Different Delimiters

The extension auto-detects these delimiters:
- Comma (`,`) - Default
- Semicolon (`;`)
- Tab (`\t`)
- Pipe (`|`)

Example with semicolon:
```csv
Name;Ticket;Email
Alice Johnson;5001;alice@example.com
Bob Smith;5002;bob@example.com
```

## Special Cases

### Duplicate Tickets

```csv
Name,Ticket
Alice Johnson,12345
Bob Smith,12345  ← Duplicate detected!
```

**Behavior**: 
- Duplicates are detected and reported
- You can choose to:
  - Keep all entries (both have chance to win)
  - Remove duplicates (keep first occurrence)
  - Cancel and fix the data

### Empty Values

```csv
Name,Ticket,Email
Alice Johnson,5001,alice@example.com
Bob Smith,5002,              ← Empty email is OK
,5003,unknown@example.com    ← Empty name is NOT OK
Charlie Brown,,charlie@example.com  ← Empty ticket is NOT OK
```

**Rules**:
- Name and Ticket are required
- Email and other fields can be empty
- Rows with missing required fields are skipped

### Special Characters

```csv
Name,Ticket
José García,ñ-001       ← Unicode supported
李明,中-002              ← Chinese characters OK
Marie-Françoise,fr-003  ← Accented characters OK
O'Brien,ie-004         ← Apostrophes OK
"Smith, John",us-005   ← Quotes for commas in values
```

## File Size Limits

| Participants | File Size (approx) | Performance |
|--------------|-------------------|-------------|
| 100 | 5 KB | Instant |
| 1,000 | 50 KB | < 1 second |
| 5,000 | 250 KB | < 2 seconds |
| 10,000 | 500 KB | < 5 seconds |
| 50,000+ | 2.5 MB+ | May be slow |

**Recommended maximum**: 10,000 participants

## Preparing Your CSV

### From Excel

1. Open your data in Excel
2. File → Save As
3. Choose "CSV (Comma delimited) (*.csv)"
4. Click Save

### From Google Sheets

1. Open your spreadsheet
2. File → Download → Comma-separated values (.csv)

### From a Database

```sql
-- Example SQL export
SELECT 
  customer_name AS Name,
  ticket_number AS Ticket,
  email AS Email
FROM raffle_entries
INTO OUTFILE 'raffle.csv'
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n';
```

## Validation Checklist

Before uploading, check:

- [ ] First row contains headers
- [ ] Name column exists
- [ ] Ticket column exists
- [ ] No empty rows in the middle
- [ ] Ticket numbers are unique (if required)
- [ ] File is saved as .csv
- [ ] Encoding is UTF-8
- [ ] File size is under 10MB

## Common Issues

### Issue: "No valid columns detected"

**Solution**: Ensure your headers match supported column names (see list above)

### Issue: "Too many duplicates"

**Solution**: 
1. Review your data for duplicate ticket numbers
2. Use Excel's Remove Duplicates feature
3. Or allow duplicates if intentional

### Issue: "File too large"

**Solution**:
1. Split into multiple competitions
2. Remove unnecessary columns
3. Compress by removing extra spaces

### Issue: "Special characters not displaying"

**Solution**: 
1. Save file with UTF-8 encoding
2. In Excel: Save As → Tools → Web Options → Encoding → UTF-8

## Best Practices

1. **Use consistent formatting**: Don't mix formats in the same column
2. **Keep tickets simple**: Use numbers or simple codes
3. **Test with small file first**: Upload 10 rows to test
4. **Backup your data**: Keep original files
5. **Remove personal data**: Only include necessary information

## Sample Files

Download sample CSV files:

- [Simple Raffle (10 entries)](https://github.com/CodingButter/raffle-spinner/blob/main/samples/simple.csv)
- [Medium Raffle (100 entries)](https://github.com/CodingButter/raffle-spinner/blob/main/samples/medium.csv)
- [Large Raffle (1000 entries)](https://github.com/CodingButter/raffle-spinner/blob/main/samples/large.csv)

---

*Next: Learn about [[Managing Competitions]] to organize multiple raffles*