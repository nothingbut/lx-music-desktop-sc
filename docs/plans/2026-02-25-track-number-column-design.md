# Track Number Column Design

**Date:** 2026-02-25
**Status:** Approved
**Author:** User + Claude Code

## Overview

Add a track number column to all song list tables throughout the application. The track number will display the `meta.trackNo` field from music metadata, which represents the album track number from the music source.

## Requirements

1. Display track number data from existing `item.meta.trackNo` field
2. Show both the existing `#` (index) column and new track number column
3. Always visible (not configurable)
4. Apply to all song list pages
5. Display `--` for empty/null track numbers

## Architecture

### Affected Components

Four main components will be modified:

1. **Material OnlineList** (`src/renderer/components/material/OnlineList/index.vue`)
   - Used by: Search results, Leaderboard pages

2. **Music List** (`src/renderer/views/List/MusicList/index.vue`)
   - Used by: User's personal music lists

3. **Download List** (`src/renderer/views/Download/index.vue`)
   - Used by: Download page

4. **Song List Detail** (location TBD during implementation)
   - Used by: Song list detail views

### Component Architecture

Each component maintains its existing dual-layout structure:
- Layout with action buttons visible
- Layout with action buttons hidden

Both layouts will receive the track number column.

## Implementation Details

### Column Placement

Track number column will be positioned:
```
[#] [Track #] [Name] [Singer] [Album] [Time] [Actions?]
```

### Column Specifications

**Header:**
- Label: i18n key `music_track_number`
- Width: 5%
- Alignment: Center
- Style: Same as other header cells

**Cell:**
- Content: `{{ item.meta.trackNo || '--' }}`
- Width: 5%
- Alignment: Center
- CSS class: `no-select` (prevent text selection)
- Style: Consistent with `#` column

### Column Width Adjustments

**With Action Buttons:**
- Before: `#` (5%) + Name (auto) + Singer (22%) + Album (22%) + Time (9%) + Actions (16%)
- After: `#` (5%) + Track (5%) + Name (auto) + Singer (20%) + Album (20%) + Time (9%) + Actions (16%)

**Without Action Buttons:**
- Before: `#` (5%) + Name (auto) + Singer (24-25%) + Album (27-28%) + Time (10%)
- After: `#` (5%) + Track (5%) + Name (auto) + Singer (22%) + Album (25%) + Time (10%)

The name column retains auto-flex for overflow handling.

## Internationalization

Add new translation key to `src/lang/` files:

**Key:** `music_track_number`

**Translations:**
- English (en_US): "Track #"
- Simplified Chinese (zh_CN): "音轨"
- Traditional Chinese (zh_TW): "音軌"

## Display Logic

```javascript
{{ item.meta.trackNo || '--' }}
```

**Behavior:**
- Valid track numbers: Display as-is
- Null/undefined/empty: Display "--"
- No parsing or formatting applied

**Data Sources:**
- Online sources (kw, kg, tx, mg): From API `trackNo` field
- Local files: From ID3 `TRCK` tag via music metadata
- All data already exists in music objects

## Error Handling

Minimal error handling required since we're only displaying existing data:

1. Use optional chaining for safety: `item.meta?.trackNo || '--'`
2. No try-catch needed (no operations that throw)
3. Trust source data formatting
4. Graceful degradation with "--" fallback

## Testing Strategy

**Manual Testing Checklist:**

Pages to verify:
- [ ] Search results page
- [ ] Leaderboard page
- [ ] My Lists page
- [ ] Song List Detail page
- [ ] Download page

Layout variants:
- [ ] With action buttons visible
- [ ] With action buttons hidden

Data scenarios:
- [ ] Songs with track numbers display correctly
- [ ] Songs without track numbers show "--"
- [ ] Different sources (kw, kg, tx, mg, local)

Visual checks:
- [ ] Column alignment is correct
- [ ] No horizontal overflow
- [ ] Text doesn't truncate unexpectedly
- [ ] Responsive on window resize
- [ ] Font styling matches other columns
- [ ] Spacing is consistent

## Edge Cases

1. **Missing trackNo field:** Handled by `||` fallback to "--"
2. **Different track formats:** Pass through as-is (e.g., "1", "01", "1/12")
3. **Missing meta object:** Handled by optional chaining
4. **Local vs online sources:** Both use same metadata structure

## Implementation Notes

- No data fetching changes required
- No state management changes required
- Purely presentational UI modification
- No performance impact (data already loaded)
- No breaking changes to existing functionality

## Non-Goals

- Making column visibility configurable
- Parsing/formatting track number values
- Sorting by track number
- Filtering by track number
- Showing track numbers in other UI contexts (play bar, modals, etc.)
