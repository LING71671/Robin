# Robin V0.1 terminal interface

This guide defines the shared OpenTUI shell for the local playlist, library, history, and transfer workflows. The TUI is keyboard-operated in an interactive terminal. Explicit commands continue to use their documented output conventions.

## Navigation and focus

| View | First task |
| --- | --- |
| Playlists | Browse local playlists, open a playlist in saved order, or create one. The empty view opens with focus on the import entry. |
| Library | Search tracks by title or artist. Favorites appear as marked tracks. Use the track actions to add, edit, delete, favorite, or record a listen. |
| History | Read manually recorded listens, newest first. Preserve the recorded title, artist, and time when the original track changes or is deleted. |
| Transfer | Choose a source or an export task. From an open playlist, the export entry should retain that playlist as the subject. |

Top-level tabs keep the four destinations visible at standard widths without using a permanent sidebar. Wide playlist views can show the list and its preview together. Compact views keep one working pane and name the current destination in the header.

Use `1` through `4` to change views outside a text field. Arrow keys move within the focused list. Enter opens the focused item, and Tab visits interactive regions. In a text field, number keys enter text, Enter submits the field or form, and validation keeps focus there. In a review screen, Enter acts on the focused choice, including an explicitly selected confirmation. Escape dismisses a form or returns to the preceding view without committing an unconfirmed write. The footer lists the keys available in the current state.

On return, restore the originating region, selected item, and scroll position where possible. Keep the same item in view after a resize. If the item was removed, focus the nearest remaining item.

The implemented first pass connects the playlist browser and creation form to the ordered local playlist API. Library and History use their existing workflows. The Transfer view currently points to the available NetEase command. Interactive platform sign-in, import review, and file export have separate feature work.

## Layout and states

- Start in Playlists. At wide sizes show the playlist list and the current playlist entries side by side. Use aligned positions, titles, and artists. Duplicate tracks are separate entries and keep their positions.
- Below the wide breakpoint, use a single pane and Enter to open the selected playlist. Start visual checks at 100×28, 80×24, and 60×20. On narrow terminals favor titles over secondary columns. Cut by display cells at a grapheme boundary and use an ellipsis. Open details for the full title and artist.
- Distinguish the active view with brackets. The active row has an arrow and a warm-gray background. Use text to name loading, empty, partial-result, success, and error states. Network and local-service failures give a way to retry. A second explicit action confirms deleting a track from the library and all playlists.
- The shell uses warm paper, graphite text, and a muted orange accent. The robin is built from terminal slashes with a gold-orange breast. Place it in open space on the empty or waiting state. Dense lists and narrow screens prioritize working data.

With the same synthetic playlist, the 80×24 track list can show the full 66-cell title, and the 60×20 list shows an ellipsis. At either size, Enter opens the title and artist in a wrapping detail view. Escape returns to the same playlist entry, including when a track appears more than once.

```text
80×24 track list
▸ 1  戴上耳机以后才听见城市另一端传来的雨声与远处车站缓缓驶出的末班列车

60×20 track list
▸ 1  戴上耳机以后才听见城市另一端传来的雨声与远处车站缓…
```

## Transfer and sign-in

An import starts with a Robin JSON v1 file or a supported platform. NetEase Cloud Music, QQ Music, and Kugou Music are V0.1 release requirements. Show current provider availability. Selecting a provider with a saved sign-in can go straight to playlist selection. During sign-in, show the provider, the current state, the expiry, and the keys available in that state. After scanning, ask the user to confirm in the provider app. Continue to provider playlist selection when authorized. If sign-in fails, show the reason and the available recovery action.

### QR layout and resize recovery

The examples use the same synthetic text payload, `ROBIN DEMO`, with a 21-module symbol. The quiet zone makes it 29 modules across and packing two module rows per terminal row uses 15 rows. The demo label sits outside the quiet zone.

| Terminal | Layout | Keyboard and recovery |
| --- | --- | --- |
| 80×24 | The Transfer tab stays visible. Provider, scanning instructions, status, and expiry are on the left. The QR code is on the right. | `Esc Back` returns to provider selection. `r New code` requests a replacement. |
| 60×20 | The header shows Transfer and the provider. The instruction and status sit above a centered QR code. Three text rows and two footer rows leave 15 rows for this sample code. | Keep the same keys in the footer. |
| 60×16 | Keep the provider and expiry visible. Show “Resize to show the code” and “Add 4 rows.” The QR area is omitted. | `Esc Back` cancels the attempt and returns focus to the selected provider. Increase the terminal height to recover. |

- Render static, square modules using dark charcoal-brown `#2A211C` and solid warm white `#FFF9EF`. Keep at least four light modules on all sides. Place all copy, focus decoration, and motion outside this area. With half-block rendering at a 2:1 cell aspect ratio, the final unused half cell remains light.
- Measure the current symbol including its quiet zone against the available columns and rows after reserving padding, labels, status, and footer. Count wrapped text rows. Use a compact header when needed. A larger symbol may need a taller window even at 60×20. A 25-module symbol plus the quiet zone uses 17 rows and needs at least 22 rows with the same compact text.
- If the whole symbol cannot fit, show which dimension needs more room and keep `Esc Back` available. Keep the session and its expiry running. When space returns, redraw the same code if it is still valid. If it expired while hidden, show the expired state and offer `r New code` when space is available. A replacement code gets its own fit check.
- Use synthetic payloads in previews and captures. Production scan reliability across terminal fonts and cell aspect ratios, provider authorization, and end-to-end verification are tracked in [Issue #13](https://github.com/LING71671/Robin/issues/13).

After the user chooses an account playlist, show available counts while reading. If a page fails, show that the results are partial and expose retry before offering to accept the partial set. Preview the changes by category and require explicit confirmation before any import write. Completion offers the resulting local playlist. Export shows the current playlist and destination path. The Robin JSON v1 round trip preserves the playlist name, track order, and intentional repetitions between independent local libraries.

Library and playlist forms submit an explicit save, and delete actions require a separate confirmation. Recording a listen is explicit. Signing in authorizes the source, and the same import review and confirmation apply to file and platform imports. Preview the selected playlist and path before writing an export. Ordered playlist editing and its end-to-end checks are tracked in [Issue #11](https://github.com/LING71671/Robin/issues/11).

## Motion

The shell introduces the orange hatch briefly. While the empty playlist view is still waiting after about half a second, the robin closes and reopens its eye. Keep the mascot in place while the first playlist is named. After saving, the confirmation appears beside the playlist and the robin dips its head once without shifting its feet. The mascot stays perched until the next action. On normal exit the robin crouches, turns, and alternates wing positions as it rises across the terminal cells for about 0.7 seconds. The exit animation finishes before releasing the renderer. Keep Ctrl+C available for immediate interruption.

Navigation changes the view and focus immediately. The orange marker slides along the rule for about 0.2 seconds, leaving a short, lighter trail as it moves. Tab positions stay fixed, and rapid input retargets the marker from its current position. Set `ROBIN_REDUCE_MOTION=1` to use static feedback. Compact terminals show the active view in the title and omit the bird when it cannot fit.

The import confirmation may reuse the nod after the API confirms the write. Show the success message and action right away. Keep the QR render and its margin clear of any decorative animation.
