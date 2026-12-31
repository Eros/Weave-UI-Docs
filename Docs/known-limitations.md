# Known limitations

This page lists what USS and Weave UI can't do, what is only emulated, and what hasn't been verified yet. If you
want the evidence behind a point, it's in the development repository's decision records (`docs/decisions`).

## Unity versions and platforms

- **The minimum is Unity 6000.3.** The package's EditMode tests pass on 6000.3.30f1, 6000.4.0f1 and 6000.7.1f1
  (Windows, Mono editor). The Basic Menu, Settings Menu and Shop samples were also clicked through in players built with
  High managed stripping: Mono on 6000.3 and 6000.7, IL2CPP on 6000.4 and 6000.7. Versions in between haven't been run.
- **6000.0-6000.2 aren't supported.** This comes from reading Unity's C# source (UnityCsReference), not from running
  those editors. What it showed:

  | Area | 6000.0-6000.2 | Effect on Weave UI |
  |---|---|---|
  | Escaped selectors (`.hover\:bg-red-500:hover`, `.w-1\/2`, `.p-0\.5`) | ❌ The importer turns each selector back into text and re-reads it with a regex that only accepts `[\w-]` in class names. 6000.3+ read the parser's class name directly | 3,760 of the 6,906 rules in `utilities.uss` can't match: every `hover:`, `focus:`, `active:` and `disabled:` variant, plus fractions and decimals. Each variant would also log `Unknown pseudo class "bg-red-500"` |
  | `aspect-ratio`, `filter` | ❌ Not USS properties until 6000.3 | Import warnings, no effect |
  | `_xHH` alias selectors (`dark:`, breakpoints, `group-hover:`) | ✅ Identifier-safe | Would work |
  | Unity 6 APIs: `TabView`/`Tab`, `[UxmlElement]`/`[UxmlAttribute]`, `DataBinding`/`[CreateProperty]` (incl. bindable `enabledSelf`), `canGrabFocus`, `FindObjectsByType(FindObjectsSortMode)` | ✅ Present | Would compile |
  | Selector specificity | Plain integer score; 6000.4 uses a per-type struct (6000.3 still uses the integer) | No difference for Weave's selectors (no ids, fewer than 10 classes) |

  Supporting 6000.0 would mean emitting `_xHH` aliases for those compound selectors as well, and then they would
  stop previewing in UI Builder (the option decision 0001 rejected). Since 6000.3 is an LTS release, raising the
  minimum was the better trade.
- **IL2CPP:** the interaction system's invokers have been verified on IL2CPP for Windows x64 (Unity 6000.4), where a
  click allocates nothing. No other AOT platform has been tested.
- **Runtime cursors:** USS cursor keywords (`cursor: link`, ...) only work in the editor. In a player you need texture
  cursors.

## Tailwind pipeline

- **You supply the Tailwind CLI.** Weave UI includes no executable and downloads nothing. Install Tailwind CSS v4
  yourself (npm or the standalone executable) and point *Project Settings → Weave UI → Tailwind CLI path* at it, or
  put `tailwindcss` on your PATH.
- **Tested with v4.3.3.** Other 4.x versions should work. The settings page warns about other major versions,
  because the generated input and the post-processor are v4-only.
- **You don't need the pipeline for the native utilities.** Those are generated from your tokens inside Unity.

## USS can't do these (the classes are dropped, with a warning)

| Area | Not available |
|---|---|
| Effects | `box-shadow`, `backdrop-filter`, `outline`, `border-style` (borders are solid) |
| Text | `line-height`, `text-decoration`, `text-transform`; `font-weight` other than bold. `font-*` weights and `italic` share one USS property, so the last class wins |
| Layout | `z-index`, `order`, `align-items: baseline`, `align-content: space-between` |
| Selectors | `:first-child`, `:focus-visible`, attribute selectors, `::before`/`::after`, sibling combinators, `peer-*` variants |
| At-rules | `@media` other than min-width breakpoints, `dark` and `hover` (those are mapped; see below), `@supports`, `@container`, `@starting-style` and other at-rules around class rules |
| Composition | Several `filter`, `translate` or `scale` utilities on one element don't combine; the last one wins |

`tailwind-report.txt` (Tailwind pipeline) lists every dropped class and the reason. A console warning names each
dropped class you wrote yourself.

## Rewritten at build time (works, but not literally)

Some CSS would make Unity reject the stylesheet, or break the panel, if it were passed through untouched. The
post-processor converts it instead:

- `rem`/`em` become px (base 16, configurable).
- `calc()` is folded to a value.
- `oklch()`, `oklab()`, `hsl()` and `color-mix()` become `rgba()`/hex.
- `cubic-bezier()` becomes the nearest USS easing keyword.
- Percentages for `opacity` and `scale` become numbers.
- Logical properties (`padding-inline-start`, `text-align: start`, ...) become left/right, plus a mirrored rule under
  `dir-rtl`. So does `flex-direction: row`.
- `inset-*` is expanded.

If you write USS by hand, stay away from the raw forms. An unknown function in a value breaks every later style
update on that panel.

## Emulated at runtime

- **Breakpoints and dark mode:** `md:` and similar apply while an ancestor has `bp-md`; `dark:` applies under
  `theme-dark`. `ScreenHost` sets both on its screen container (`BreakpointController`, `ThemeService`). Outside a
  `ScreenHost`, add the classes yourself.
- **`gap-*`** is done with margins:
  - On a flex row or column, children after the first get a leading margin, which replaces their own margin on that
    side.
  - With `flex-wrap`, every child gets trailing margins and the container a negative one.
  - Grid layouts handle gap themselves.
- **`grid grid-cols-N grid-rows-N col-span-N row-span-N`** on plain elements:
  - Children are positioned absolutely (CSS sparse auto-placement).
  - Rows are as tall as their tallest single-row child; children aren't stretched (like `items-start`).
    `grid-rows-N` rows are equal (the tallest one's height, or a share of a taller fixed height), and
    `row-span-full` spans all of them from the top row.
  - The container gets a min-height that fits the rows, or its own `min-h-*` if that is taller (read once, when the
    grid layout attaches).
  - Not supported: named areas, `minmax()`, `auto-flow dense`, arbitrary templates (`grid-cols-[...]`).
- **Variant classes need their alias class.** `dark:`, `md:` and `group-hover:` match through an `_xHH` alias that
  screens add when they build their layout, and `Ui.Class()` adds too. `WeaveGrid` adds them to its cells. For
  anything else you instantiate later, such as ListView rows from a template, call `WeaveClassAliases.Apply(element)`
  (the sample's controls screen shows this).
- **Layout utilities are attached when a screen builds its layout.** For trees built later, or classes or children
  added later, call `UtilityLayout.Apply(element)` (it re-runs the layout). Children that grow, hide or leave are
  followed on their own. In Tailwind's report these show as *handled at runtime*.

## Controls

- **`change="Method"` handlers fire when the player changes a value,** or when code sets one directly. They don't
  fire when a data binding writes the model's value into the control (the first write when a screen appears, a
  revert, a load). Weave tells these apart by checking whether the control's bound `value` or `index` already equals
  the source, after the binding's converters.
- **Unity's own disabled styles** (for example a grey button background) can show through Weave's variants.
- **Dropdown menus** open at the panel root, outside your screen, so their style in `controls.uss` is global.
- **Tooltips** come from `ScreenHost`'s `TooltipController`. Outside a `ScreenHost` you have to create one yourself.
  A tooltip shows for the element under the pointer, or for the one that Tab, the arrow keys or a gamepad just moved
  focus to. Clicking an element or calling `Focus()` from code doesn't show one.
- **Long-press and value-changed handlers can't be bound to grids.**
- **ColorPicker** hides its alpha bar until you set `show-alpha="true"`. The bar has no checkerboard behind it.
- **Typewriter** lays out the whole line and hides the part it hasn't typed yet with `<alpha=#00>`. Two things follow
  from that: a `<color>` tag that carries its own alpha will show early if it's in the hidden part, and with rich text
  turned off there is no hidden part, so the line re-wraps as it types.
- **InputPrompt** only notices gamepads if the Input System package (1.1 or newer) is installed; it switches on any
  button press. Without the package, key and mouse presses still switch to keyboard glyphs, but you have to call
  `InputGlyphs.Report` yourself for pads. The built-in text glyphs cover `submit`, `cancel` and `menu`. Any other
  action shows its name until you add a glyph set.
- **Context menus** have a single level. There are no submenus.

## Grid

- **Dragging:** only one pointer can drag at a time. When the dragged item is within `AutoScrollEdge` (40 by default)
  of a scrolling grid's edge, the grid under it scrolls, and scrolls faster the closer it gets (`AutoScrollSpeed`,
  600 per second at the very edge).
- **Occupancy maps:** placed items aren't virtualised (slots are). Swapping an occupancy item with an item in a plain
  grid is rejected.
- **Stale cells:** cells refresh when the grid refreshes or the item notifies a property change. Changing what an
  item's properties return without notifying won't update its cell.
- **Selection** is stored by slot index: it stays on the slot when items move.

## Transitions and theming

- **Screen lifecycle doesn't wait for transitions.** `OnShow`, `OnHide` and `OnClosed` run immediately; only the
  visual hide or removal waits. A leaving screen stops taking pointer input. If no transition event arrives, the
  leave callback runs after 1 s at the latest.
- **Controls fade their colours over 0.12 s.** Code that reads `resolvedStyle` right after a change sees the old
  colour until the transition ends.
- **The light palette covers the controls' semantic variables.** Utility classes in your own markup need `dark:`
  pairs to switch with it.

## Right-to-left

- **Direction is set for a whole host.** `dir-rtl` sits on the screen host's container, and because USS has no
  `:not()`, putting `dir-ltr` on something lower down doesn't undo it for that subtree. If you need one row to stay
  left to right under `dir-rtl`, set its direction inline (`style.flexDirection = FlexDirection.Row`), which isn't
  mirrored.
- **Under `dir-rtl`, a logical class beats a physical one on the same side.** `ps-4` wins over `pr-2` on the same
  element, for example, because the mirror rules have the specificity of two classes.
- **Mirrors reset the other side to `initial`,** which is what CSS would do by leaving it unset. So `ps-4 pl-2` on one
  element loses its `pl-2` under `dir-rtl`.
- **Inline styles don't mirror** (`style.flexDirection = Row`, `style.paddingLeft`). This is why `Ui.Row()` uses the
  `flex-row` class.
- **Not mirrored:** grid layouts (`grid-cols-*`), `WeaveGrid` slot order, the colour picker's gradients, and dropdown
  menus (they open at the panel root, outside the host).
- **Text alignment:** plain labels keep Unity's left alignment, so use `text-start` on them. Under `dir-rtl` Weave
  right-aligns field labels, the text inside text inputs and dropdowns, and titles, dialogs and tooltips.
- **Arabic shaping needs the advanced text generator.** That is a project setting (*Project Settings → UI Toolkit →
  Advanced Text Generator*) plus `-unity-text-generator: advanced` in your own USS. Weave UI can't turn it on for
  you, because the property logs an error while the setting is off. Without it, Arabic-script letters don't join and
  mixed-direction text stays in the order it was stored.
- **Locale direction** comes from a fixed list of right-to-left language codes (and `-Arab`/`-Hebr` script tags).
  It doesn't use `CultureInfo`, because IL2CPP builds with invariant globalization report every culture as left to
  right.

## Localization

- **Needs com.unity.localization 1.5 or newer.** Weave detects the package with a version define. Without it,
  `Localize`, `LocalizedText`, `LocalizedTitle`, `LocalizedButton` and the locale following aren't compiled at all.
  Setting `Theme.Direction` yourself still works.
- **Locale following needs Localization Settings.** If the project has the package but no Localization Settings
  asset, `ScreenHost` leaves the direction alone.
- **The builder uses separate names** (`LocalizedText`, rather than a `Text(LocalizedString)` overload). With an
  overload, every assembly that calls `Text("...")` would have to reference Unity.Localization.
- **Dropdown choices and tab labels** aren't localized by Weave. Bind them yourself.

## Skins

- **One background image per state:** USS draws a single background image, so layered art (fill + frame) has to be
  flattened into one sprite per state.
- **Skins out-rank utility classes** on the parts they skin, so a utility on a skinned button won't show through.

## Editor tools

- **Preview window:**
  - It runs in an editor panel, so Unity's base widget colours come from the editor theme rather than the runtime
    one. Weave's controls override almost all of them.
  - Hover, Active and Focus can't be forced (UI Toolkit has no public way to), so the Live column shows them as you
    hover, press or Tab to its controls.
- **Tokens JSON** covers colours, spacing, radii, font sizes and weights, breakpoints, durations and easings. Other
  token types, such as shadows and typography composites, are skipped on import. A `cubicBezier` easing becomes the
  nearest USS keyword.
- **Handler `link.xml`:** the build step looks for the method names used in `click`, `change` and `drop` attributes
  across the project's UXML, and keeps methods with those names on screens, on the view model types the screens
  declare, and on `ViewModel` subclasses. Methods marked `[OnClick]` and the like are kept on any type. A method named
  only in UXML on some other object you bind yourself still needs `[Preserve]`. So do the
  handlers in a UXML file that isn't valid XML; the build logs a warning naming the file.
