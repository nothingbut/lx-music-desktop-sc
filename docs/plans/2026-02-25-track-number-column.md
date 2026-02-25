# Track Number Column Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add a track number column to all song list tables displaying the album track number from music metadata.

**Architecture:** Modify four Vue components to add a new table column between the index (#) column and song name column. Update i18n files for column headers. No data fetching or state changes needed—purely presentational UI modification.

**Tech Stack:** Vue 3, Pug templates, TypeScript, i18n

---

## Task 1: Add i18n translations for track number column

**Files:**
- Modify: `src/lang/en-us.json:189` (near music_album)
- Modify: `src/lang/zh-cn.json:189` (near music_album)
- Modify: `src/lang/zh-tw.json:189` (near music_album)

**Step 1: Add English translation**

Edit `src/lang/en-us.json` and add after line 189 (after "music_album"):

```json
  "music_album": "Album",
  "music_track_number": "Track #",
```

**Step 2: Add Simplified Chinese translation**

Edit `src/lang/zh-cn.json` and add after line 189 (after "music_album"):

```json
  "music_album": "专辑",
  "music_track_number": "音轨",
```

**Step 3: Add Traditional Chinese translation**

Edit `src/lang/zh-tw.json` and add after line 189 (after "music_album"):

```json
  "music_album": "專輯",
  "music_track_number": "音軌",
```

**Step 4: Verify JSON syntax**

Run: `npm run lint -- src/lang/*.json`
Expected: No syntax errors

**Step 5: Commit translations**

```bash
git add src/lang/en-us.json src/lang/zh-cn.json src/lang/zh-tw.json
git commit -m "feat: add track number column translations

Add i18n keys for music_track_number in all language files.

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

---

## Task 2: Add track number column to Material OnlineList component

**Files:**
- Modify: `src/renderer/components/material/OnlineList/index.vue:8-22` (table headers)
- Modify: `src/renderer/components/material/OnlineList/index.vue:34-72` (table cells with action buttons)
- Modify: `src/renderer/components/material/OnlineList/index.vue:62-72` (table cells without action buttons)

**Step 1: Add header column (action buttons visible variant)**

Edit `src/renderer/components/material/OnlineList/index.vue` at line 8-14, change:

```pug
tr(v-if="actionButtonsVisible")
  th.num(style="width: 5%;") #
  th.nobreak {{ $t('music_name') }}
  th.nobreak(style="width: 22%;") {{ $t('music_singer') }}
  th.nobreak(style="width: 22%;") {{ $t('music_album') }}
  th.nobreak(style="width: 9%;") {{ $t('music_time') }}
  th.nobreak(style="width: 16%;") {{ $t('action') }}
```

To:

```pug
tr(v-if="actionButtonsVisible")
  th.num(style="width: 5%;") #
  th.num(style="width: 5%;") {{ $t('music_track_number') }}
  th.nobreak {{ $t('music_name') }}
  th.nobreak(style="width: 20%;") {{ $t('music_singer') }}
  th.nobreak(style="width: 20%;") {{ $t('music_album') }}
  th.nobreak(style="width: 9%;") {{ $t('music_time') }}
  th.nobreak(style="width: 16%;") {{ $t('action') }}
```

**Step 2: Add header column (action buttons hidden variant)**

Edit `src/renderer/components/material/OnlineList/index.vue` at line 16-22, change:

```pug
tr(v-else)
  th.num(style="width: 5%;") #
  th.nobreak {{ $t('music_name') }}
  th.nobreak(style="width: 24%;") {{ $t('music_singer') }}
  th.nobreak(style="width: 27%;") {{ $t('music_album') }}
  th.nobreak(style="width: 10%;") {{ $t('music_time') }}
```

To:

```pug
tr(v-else)
  th.num(style="width: 5%;") #
  th.num(style="width: 5%;") {{ $t('music_track_number') }}
  th.nobreak {{ $t('music_name') }}
  th.nobreak(style="width: 22%;") {{ $t('music_singer') }}
  th.nobreak(style="width: 25%;") {{ $t('music_album') }}
  th.nobreak(style="width: 10%;") {{ $t('music_time') }}
```

**Step 3: Add table cell (action buttons visible variant)**

Edit `src/renderer/components/material/OnlineList/index.vue` at line 34-46, find the row with action buttons and add track number cell after the index cell:

```pug
div.list-item-cell.no-select.num(style="flex: 0 0 5%;" @click.stop) {{ index + 1 }}
div.list-item-cell.no-select.num(style="flex: 0 0 5%;") {{ item.meta?.trackNo || '--' }}
div.list-item-cell.auto.name
```

Full context (lines 34-46):

```pug
div.list-item-cell.no-select.num(style="flex: 0 0 5%;" @click.stop) {{ index + 1 }}
div.list-item-cell.no-select.num(style="flex: 0 0 5%;") {{ item.meta?.trackNo || '--' }}
div.list-item-cell.auto.name
  span.select.name(:aria-label="item.name") {{ item.name }}
  span.no-select.badge.badge-theme-primary(v-if="item.meta._qualitys.flac24bit") {{ $t('tag__lossless_24bit') }}
  span.no-select.badge.badge-theme-primary(v-else-if="item.meta._qualitys.ape || item.meta._qualitys.flac || item.meta._qualitys.wav") {{ $t('tag__lossless') }}
  span.no-select.badge.badge-theme-secondary(v-else-if="item.meta._qualitys['320k']") {{ $t('tag__high_quality') }}
  span.no-select.badge.badge-theme-tertiary(v-if="sourceTag") {{ item.source }}
div.list-item-cell(style="flex: 0 0 20%;")
  span.select(:aria-label="item.singer") {{ item.singer }}
div.list-item-cell(style="flex: 0 0 20%;")
  span.select(:aria-label="item.meta.albumName") {{ item.meta.albumName }}
div.list-item-cell(style="flex: 0 0 9%;")
```

**Step 4: Add table cell (action buttons hidden variant)**

Edit `src/renderer/components/material/OnlineList/index.vue` at line 62-72, find the row without action buttons and add track number cell after the index cell:

```pug
div.list-item-cell.no-select.num(style="flex: 0 0 5%;" @click.stop) {{ index + 1 }}
div.list-item-cell.no-select.num(style="flex: 0 0 5%;") {{ item.meta?.trackNo || '--' }}
div.list-item-cell.auto.name
```

Full context (lines 62-72):

```pug
div.list-item-cell.no-select.num(style="flex: 0 0 5%;" @click.stop) {{ index + 1 }}
div.list-item-cell.no-select.num(style="flex: 0 0 5%;") {{ item.meta?.trackNo || '--' }}
div.list-item-cell.auto.name
  span.select.name(:aria-label="item.name") {{ item.name }}
  span.no-select.badge.badge-theme-primary(v-if="item.meta._qualitys.flac24bit") {{ $t('tag__lossless_24bit') }}
  span.no-select.badge.badge-theme-primary(v-else-if="item.meta._qualitys.ape || item.meta._qualitys.flac || item.meta._qualitys.wav") {{ $t('tag__lossless') }}
  span.no-select.badge.badge-theme-secondary(v-else-if="item.meta._qualitys['320k']") {{ $t('tag__high_quality') }}
  span.no-select.badge.badge-theme-tertiary(v-if="sourceTag") {{ item.source }}
div.list-item-cell(style="flex: 0 0 22%;")
  span.select(:aria-label="item.singer") {{ item.singer }}
div.list-item-cell(style="flex: 0 0 25%;")
```

**Step 5: Test Material OnlineList in dev mode**

Run: `npm run dev`

1. Navigate to Search page
2. Search for a song
3. Verify track number column appears between # and Name
4. Verify songs with track numbers show values
5. Verify songs without track numbers show "--"
6. Test both action buttons visible/hidden (toggle in settings)

Expected: Track number column displays correctly in all scenarios

**Step 6: Commit Material OnlineList changes**

```bash
git add src/renderer/components/material/OnlineList/index.vue
git commit -m "feat: add track number column to Material OnlineList

Add track number column between index and name columns for both
action button variants. Display meta.trackNo or '--' for empty values.

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

---

## Task 3: Add track number column to Music List component

**Files:**
- Modify: `src/renderer/views/List/MusicList/index.vue:6-20` (table headers)
- Modify: `src/renderer/views/List/MusicList/index.vue:34-54` (table cells with action buttons)
- Modify: `src/renderer/views/List/MusicList/index.vue:66-83` (table cells without action buttons)

**Step 1: Add header column (action buttons visible variant)**

Edit `src/renderer/views/List/MusicList/index.vue` at line 6-12, change:

```pug
tr(v-if="actionButtonsVisible")
  th.num(style="width: 5%;") #
  th.nobreak {{ $t('music_name') }}
  th.nobreak(style="width: 22%;") {{ $t('music_singer') }}
  th.nobreak(style="width: 22%;") {{ $t('music_album') }}
  th.nobreak(style="width: 9%;") {{ $t('music_time') }}
  th.nobreak(style="width: 16%;") {{ $t('action') }}
```

To:

```pug
tr(v-if="actionButtonsVisible")
  th.num(style="width: 5%;") #
  th.num(style="width: 5%;") {{ $t('music_track_number') }}
  th.nobreak {{ $t('music_name') }}
  th.nobreak(style="width: 20%;") {{ $t('music_singer') }}
  th.nobreak(style="width: 20%;") {{ $t('music_album') }}
  th.nobreak(style="width: 9%;") {{ $t('music_time') }}
  th.nobreak(style="width: 16%;") {{ $t('action') }}
```

**Step 2: Add header column (action buttons hidden variant)**

Edit `src/renderer/views/List/MusicList/index.vue` at line 14-20, change:

```pug
tr(v-else)
  th.num(style="width: 5%;") #
  th.nobreak {{ $t('music_name') }}
  th.nobreak(style="width: 25%;") {{ $t('music_singer') }}
  th.nobreak(style="width: 28%;") {{ $t('music_album') }}
  th.nobreak(style="width: 10%;") {{ $t('music_time') }}
```

To:

```pug
tr(v-else)
  th.num(style="width: 5%;") #
  th.num(style="width: 5%;") {{ $t('music_track_number') }}
  th.nobreak {{ $t('music_name') }}
  th.nobreak(style="width: 22%;") {{ $t('music_singer') }}
  th.nobreak(style="width: 25%;") {{ $t('music_album') }}
  th.nobreak(style="width: 10%;") {{ $t('music_time') }}
```

**Step 3: Add table cell (action buttons visible variant)**

Edit `src/renderer/views/List/MusicList/index.vue` at line 34-54, add track number cell after the index cell.

The index cell contains a transition with play icon logic. Add the track number cell after the entire index cell div:

```pug
div.list-item-cell.no-select(:class="$style.num" style="flex: 0 0 5%;")
  transition(name="play-active")
    div(v-if="playerInfo.isPlayList && playerInfo.playIndex === index" :class="$style.playIcon")
      svg(version="1.1" xmlns="http://www.w3.org/2000/svg" xlink="http://www.w3.org/1999/xlink" height="50%" viewBox="0 0 512 512" space="preserve")
        use(xlink:href="#icon-play-outline")
    div.num(v-else) {{ index + 1 }}
div.list-item-cell.no-select.num(style="flex: 0 0 5%;") {{ item.meta?.trackNo || '--' }}
div.list-item-cell.auto.name(:aria-label="item.name")
```

Also update the singer and album cell widths from 22% to 20%:

```pug
div.list-item-cell(style="flex: 0 0 20%;")
  span.select(:aria-label="item.singer") {{ item.singer }}
div.list-item-cell(style="flex: 0 0 20%;")
  span.select(:aria-label="item.meta.albumName") {{ item.meta.albumName }}
```

**Step 4: Add table cell (action buttons hidden variant)**

Edit `src/renderer/views/List/MusicList/index.vue` at line 66-83, add track number cell after the index cell:

```pug
div.list-item-cell.no-select(:class="$style.num" style="flex: 0 0 5%;")
  transition(name="play-active")
    div(v-if="playerInfo.isPlayList && playerInfo.playIndex === index" :class="$style.playIcon")
      svg(version="1.1" xmlns="http://www.w3.org/2000/svg" xlink="http://www.w3.org/1999/xlink" height="50%" viewBox="0 0 512 512" space="preserve")
        use(xlink:href="#icon-play-outline")
    div.num(v-else) {{ index + 1 }}
div.list-item-cell.no-select.num(style="flex: 0 0 5%;") {{ item.meta?.trackNo || '--' }}
div.list-item-cell.auto.name
```

Also update the singer and album cell widths from 25%/28% to 22%/25%:

```pug
div.list-item-cell(style="flex: 0 0 22%;")
  span.select(:aria-label="item.singer") {{ item.singer }}
div.list-item-cell(style="flex: 0 0 25%;")
  span.select(:aria-label="item.meta.albumName") {{ item.meta.albumName }}
```

**Step 5: Test Music List in dev mode**

Run: `npm run dev`

1. Navigate to My Lists page
2. Open a list
3. Verify track number column appears
4. Verify currently playing song still shows play icon in # column
5. Verify track numbers display correctly
6. Test both action buttons visible/hidden

Expected: Track number column displays correctly, play indicator still works

**Step 6: Commit Music List changes**

```bash
git add src/renderer/views/List/MusicList/index.vue
git commit -m "feat: add track number column to Music List

Add track number column to user's music lists, maintaining play
indicator functionality in the index column.

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

---

## Task 4: Add track number column to Download page

**Files:**
- Modify: `src/renderer/views/Download/index.vue:10-17` (table headers)
- Modify: `src/renderer/views/Download/index.vue:31-47` (table cells)

**Step 1: Add header column**

Edit `src/renderer/views/Download/index.vue` at line 10-17, change:

```pug
tr
  th.num(style="width: 5%;") #
  th.nobreak {{ $t('music_name') }}
  th.nobreak(style="width: 20%;") {{ $t('download__progress') }}
  th.nobreak(style="width: 22%;") {{ $t('download__status') }}
  th.nobreak(style="width: 10%;") {{ $t('download__quality') }}
  th.nobreak(style="width: 13%;") {{ $t('action') }}
```

To:

```pug
tr
  th.num(style="width: 5%;") #
  th.num(style="width: 5%;") {{ $t('music_track_number') }}
  th.nobreak {{ $t('music_name') }}
  th.nobreak(style="width: 18%;") {{ $t('download__progress') }}
  th.nobreak(style="width: 20%;") {{ $t('download__status') }}
  th.nobreak(style="width: 10%;") {{ $t('download__quality') }}
  th.nobreak(style="width: 13%;") {{ $t('action') }}
```

**Step 2: Add table cell**

Edit `src/renderer/views/Download/index.vue` at line 31-47, add track number cell after the index cell.

The index cell contains play icon logic for downloaded songs. Add track number after it:

```pug
div.list-item-cell.no-select(:class="$style.num" style="flex: 0 0 5%;")
  transition(name="play-active")
    div(v-if="playTaskId == item.id" :class="$style.playIcon")
      svg(version="1.1" xmlns="http://www.w3.org/2000/svg" xlink="http://www.w3.org/1999/xlink" height="50%" viewBox="0 0 512 512" space="preserve")
        use(xlink:href="#icon-play-outline")
    div.num(v-else) {{ index + 1 }}
div.list-item-cell.no-select.num(style="flex: 0 0 5%;") {{ item.metadata.musicInfo?.meta?.trackNo || '--' }}
div.list-item-cell.auto.name
```

Note: Download items have a different structure with `item.metadata.musicInfo` containing the music object.

Also update progress and status widths:

```pug
div.list-item-cell(style="flex: 0 0 18%;") {{ item.progress }}%
  span(v-if="item.status == downloadStatus.RUN && item.speed")  - {{ item.speed }}/s
div.list-item-cell(style="flex: 0 0 20%;" :aria-label="item.statusText") {{ item.statusText }}
```

**Step 3: Test Download page in dev mode**

Run: `npm run dev`

1. Navigate to Download page
2. Add a song to downloads
3. Verify track number column appears
4. Verify playing task shows play icon in # column
5. Verify track numbers from downloaded music metadata

Expected: Track number column displays, download functionality unchanged

**Step 4: Commit Download page changes**

```bash
git add src/renderer/views/Download/index.vue
git commit -m "feat: add track number column to Download page

Add track number column to download list, accessing track number from
download metadata structure.

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

---

## Task 5: Verify Song List Detail page uses Material OnlineList

**Files:**
- Verify: `src/renderer/views/songList/Detail/index.vue:30`

**Step 1: Confirm component usage**

Read `src/renderer/views/songList/Detail/index.vue` line 30 and verify it uses:

```pug
material-online-list(
  ref="listRef"
  :page="listDetailInfo.page"
  :limit="listDetailInfo.limit"
  :total="listDetailInfo.total"
  :list="listDetailInfo.list"
  :no-item="listDetailInfo.noItemLabel"
  @play-list="handlePlayList"
  @toggle-page="togglePage"
)
```

**Step 2: Test Song List Detail page**

Run: `npm run dev`

1. Navigate to Song List browser
2. Open a song list detail
3. Verify track number column appears (inherited from Material OnlineList)
4. Verify track numbers display correctly

Expected: Track number column works automatically via Material OnlineList component (already modified in Task 2)

**Step 3: Document confirmation**

No code changes needed. Song List Detail page inherits track number column from Material OnlineList component.

Add note to commit message in final task.

---

## Task 6: Comprehensive testing and final verification

**Files:**
- Test all modified components

**Step 1: Test all pages with action buttons visible**

Run: `npm run dev`

Enable action buttons in Settings:
1. Go to Settings > List
2. Enable "Show action buttons"

Test each page:
1. **Search page:** Search for songs, verify track column
2. **Leaderboard page:** View leaderboard, verify track column
3. **My Lists page:** Open a list, verify track column
4. **Song List Detail:** Open song list, verify track column
5. **Download page:** View downloads, verify track column

**Step 2: Test all pages with action buttons hidden**

Run: `npm run dev`

Disable action buttons in Settings:
1. Go to Settings > List
2. Disable "Show action buttons"

Repeat testing for all pages.

**Step 3: Test data variations**

For each page, verify:
- Songs with track numbers show the value
- Songs without track numbers show "--"
- Different music sources (kw, kg, tx, mg, local) display correctly
- Track number formats pass through as-is (e.g., "1", "01", "1/12")

**Step 4: Test visual consistency**

Check all pages for:
- Column alignment (centered like # column)
- Font size matches other columns
- No horizontal scroll introduced
- Column widths responsive on window resize
- Text doesn't truncate unexpectedly
- Spacing consistent with other columns

**Step 5: Test edge cases**

1. Empty lists show headers correctly
2. Very long track numbers don't break layout
3. Switching languages shows translated headers
4. Pagination doesn't affect track number column

**Step 6: Build production version**

Run: `npm run build`

Expected: Build completes successfully without errors

**Step 7: Create final summary commit**

```bash
git commit --allow-empty -m "feat: track number column implementation complete

Summary of changes:
- Added music_track_number i18n keys for en-us, zh-cn, zh-tw
- Added track number column to Material OnlineList component
- Added track number column to Music List component
- Added track number column to Download page
- Song List Detail inherits column from Material OnlineList

All song list tables now display track numbers between the index (#)
and song name columns, with '--' shown for empty values.

Tested across all pages with both action button variants.

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

---

## Testing Checklist

After implementation, verify:

**Pages:**
- [ ] Search results page displays track numbers
- [ ] Leaderboard page displays track numbers
- [ ] My Lists page displays track numbers
- [ ] Song List Detail page displays track numbers
- [ ] Download page displays track numbers

**Layout Variants:**
- [ ] Action buttons visible layout works
- [ ] Action buttons hidden layout works

**Data Scenarios:**
- [ ] Songs with track numbers show values
- [ ] Songs without track numbers show "--"
- [ ] All music sources display correctly (kw, kg, tx, mg, local)
- [ ] Different track number formats pass through

**Visual:**
- [ ] Column alignment is correct
- [ ] No horizontal overflow
- [ ] Responsive on window resize
- [ ] Font styling matches
- [ ] Spacing is consistent

**Functionality:**
- [ ] Play indicator still works in # column
- [ ] Column widths are appropriate
- [ ] i18n translations display correctly
- [ ] Production build succeeds

---

## Rollback Plan

If issues are found, rollback commits in reverse order:

```bash
# Rollback all changes
git revert HEAD~5..HEAD

# Or rollback specific components
git revert <commit-hash>  # For specific component fix
```

Each commit is atomic and can be reverted independently without breaking other components.
