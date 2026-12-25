# ha-location-history-card

## 1.6.0

### Minor Changes

- 3c4e3fb: Show each entity's distance travelled within the playback range next to its name, with `show_distance` to hide it and `distance_unit` (`auto`, `km` or `mi`) for the unit, also used in map screenshots.
- 4b255ca: Show Home Assistant zones on the map and each entity's time in a zone on the timeline, labelled with the zone's icon and name; `show_zones` hides them.

### Patch Changes

- 2760e4c: Keep the date range on one line and every toolbar action on one row on phones.

## 1.5.0

### Minor Changes

- 8dd47a9: Add GPX 1.1 as a track export format alongside CSV and Google Earth (KML).
- bff6b44: Show percentage progress as location history batches load. Dim dates in the range picker when no GPS records are available for the card's tracked entities, while keeping those dates selectable.

### Patch Changes

- 7b6ef2b: Show the start and end dates of the date range on one line on narrow screens.
- e9e57c3: Hide map zoom controls in exported PNG images.
- 0756a81: Show each entity's trip distance for the selected playback range in map screenshots, with an option to hide it.

## 1.4.0

### Minor Changes

- 28216b5: Refresh location history automatically when the selected dates include today. Advance the playhead and right range handle together from the previous end of detected movement when a newer movement is detected. Keep visible trails in view during live updates, pause automatic fitting after a manual map adjustment, and resume it when a timeline adjustment repositions the map.
- 779391b: Fill older sections of location playback from an optional Apple Find archive when a compatible Apple Find integration is already loaded. The card works with Home Assistant Recorder on its own.

  Fall back to Recorder and log a browser warning when Apple Find's archive database fails.

- 6e62a4e: Save the current map viewport as a PNG with an entity legend and optional name and avatar hiding. Export the selected time range for visible entities as individual CSV or Google Earth KML tracks containing only timestamps and coordinates, with optional anonymous filenames.

## 1.3.1

### Patch Changes

- 945dda7: Animate automatic map panning and zooming, and leave more space around avatars and name markers when fitting them into view.

## 1.3.0

### Minor Changes

- 5d7c648: Keep visible location markers in view during playback. Pan when they leave the map and zoom out when their spread needs more room. Arrange the date picker alongside the playback controls when space allows, adapt timeline ticks to the displayed span, and keep playback speed consistent across date ranges.

### Patch Changes

- b9147c7: Keep avatars and name markers within the map when scrubbing the timeline or jumping to a time, including while playback is paused.
- 5d7c648: Keep the playhead between the inner edges of the playback handles. At their outermost positions, those edges align with the first and last seconds of the selected dates.

## 1.2.1

### Patch Changes

- 823c779: Open the desktop date range picker above its field so the calendar stays visible when the controls are near the bottom of the dashboard.
- 823c779: Use recorded movement to set the default playback handles. Adjust the handles to trim playback while keeping the date range and timeline scale in place.

## 1.2.0

### Minor Changes

- 4707c7b: Choose one or more days with Home Assistant's date range picker. It opens on today in the Home Assistant time zone. The time field seeks within the day shown at the playhead. If the picker cannot load, the card offers a single-date field.
- acfd629: Start each selected date range with the playback handles at the first and last recorded positions and the playhead at the last position. Press Play there to start from the current left handle.
- ba93d30: The trail switch, now labelled "Show paths", switches between the recorded points joined by lines and the points on their own, instead of hiding the trail. Only the map's line layers are hidden, so it stays fast with many points.
- 9aa83a3: Letting go of a playback range handle zooms the timeline and map into the selected stretch. The expand button restores the full date range and the default playback handles. Time ticks go down to 5 minutes.

## 1.1.1

### Patch Changes

- ab4235a: Show the current Home Assistant avatar on person and device tracker markers, including during playback. A single marker without a current avatar shows the full name. For all initials, split English-style names at whitespace and count each displayed character as a name part in Chinese, Japanese, Korean, Thai, Lao, Khmer, and Burmese scripts. In a group, text markers start with the first part's initial. When initials match, show the complete given name in space-separated scripts and add the surname if the given names also match. Use the recorded name when Home Assistant has yet to load the entity's current name.

## 1.1.0

### Minor Changes

- 49c3f96: Show an available avatar on person markers, even when only one person is visible. People without avatars use the first initial of their name. When those initials match, use initials from each name part and fall back to the full name if needed.

## 1.0.3

### Patch Changes

- Improved person markers with initials and clustering.
- Refreshed the integration icon and documented common location history use cases.
