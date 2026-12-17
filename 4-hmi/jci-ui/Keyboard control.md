---
tags: [hmi, jci-ui, controls]
source: stock rootfs 74.00.324A (static read); loading, instantiation and input confirmed on the unit
---

# Keyboard control (`KeyboardCtrl`)

The on-screen keyboard used by the stock text-entry screens (Wi-Fi password, search fields).
File: `/jci/gui/common/controls/Keyboard/js/KeyboardCtrl.js` (~295 KB, most of it layout tables),
CSS next to it in `css/KeyboardCtrl.css`. Stock users wrap it in `KeyboardTmplt`
(`common/templates/Keyboard`), which declares `["common/controls/Keyboard"]` as its control list.

## Construction

`framework.instantiateControl(uiaId, parentDiv, "KeyboardCtrl", properties)`
(see [[03-framework-api]]). Properties:

| Property | Meaning |
|---|---|
| `okBtnCallback(ctrl, appData, {input})` | OK pressed; `input` = current text |
| `cancelBtnCallback(ctrl, appData, {input})` | Cancel pressed |
| `value` | initial text |
| `placeholderText` / `placeholderTextId` + `placeholderSubMap` | hint; the `Id` form reads the app dictionary of `uiaId` |
| `isPassword`, `maxChars`, `maxBytes`, `appData`, `uniqueLayout` | as named |
| `locale` | deprecated and ignored (a warning is logged), except `hex`, `numeric`, `wpa` |

`framework.destroyControl(ctrl)` calls its `cleanUp()` and removes its element.

## Layout language

The constructor (`_init`, called only from the constructor) reads the layout from
`framework.localize.getKeyboardLanguage()` and maps a few legacy codes (`ja_JP` to `ja_JP_ABC`,
`he_IL` to `he_IL_ABC`, `el_GR` to `el_GR_ABC`, `abc` to `en_US_ABC`). About 80 layouts are built in
(`en_US`, `de_DE`, `ru_RU`, `uk_UA`, `pl_PL`, `ar_SA`, `zh_CN`, ... plus `_ABC` variants).
Base layouts: `ar_SA bg_BG cn_HK cs_CS da_DK de_DE el_GR en_UK en_US es_ES es_MX et_EE fi_FI fr_CN
fr_FR he_IL hr_HR hu_HU id_ID it_IT ja_JP lt_LT lv_LV mn_TW ms_MY nl_NL no_NO pl_PL pt_BR pt_PT
ro_RO ru_RU sk_SK sr_RS sv_SE th_TH tr_TR uk_UA zh_CN zh_TW` (`en_AU` exists only as `en_AU_ABC`).
The Japanese and Chinese layouts (`ja_JP_ABC`, `zh_CN`, `zh_TW`, `cn_HK`, `mn_TW`) convert input
through a native `PredictionEngine` and its conversion dictionaries (`_loadConversionFile`).

`Localization.setKeyboardLanguage(code)` stores the code and calls `_tryInitGui()`. The globe key
(`_changeLanguageHandler`) sends `Global.SelectGlobeKey` to MMUI (`Common`), which opens the system
language screen.

## Input state

- `_inputStr`: current text; `_caretPos`: caret index in it.
- `_inputSpan`: element showing the text.
- `_btnClicked(value)` inserts a key value at the caret; `_deleteCharacter()` deletes before it.
  There is no public per-keystroke callback.
- Caret position comes from measured widths, not from the text: on each insert or delete the
  control reads the change of `_inputSpan`'s width and stores it per character
  (`_characterSizes`, spliced at `_caretPos`); `_caretOffset` and `_spanOffset` (horizontal
  scroll of the span) follow from those sums. Any extra content inside `_inputSpan` that is
  present during an insert or delete is counted into a character's width and puts the caret in
  the wrong place; such content has to be taken out of the span around those calls.
- `setAtSpeed(bool)`: the driving lock. `Global.AtSpeed` / `Global.NoSpeed` reach controls only
  through the focused app (`framework.sendMsgToFocusedApp`); the current state is
  `framework.common.getAtSpeedValue()`.

## Knob input

`handleControllerEvent(eventID)` takes the controller events of the stock Multicontroller
(`/jci/gui/common/js/Multicontroller.js`):

| Key code | keydown | keyup |
|---|---|---|
| 13 (press) | `selectStart` | `select` |
| 37 / 39 / 38 / 40 (tilt) | `leftStart` / `rightStart` / `upStart` / `downStart` | `left` / `right` / `up` / `down` |
| 77 (rotate) | `cw` | |
| 78 (rotate) | `ccw` | |
| 8 (back) | | `goBack` |

Focus entry: `acceptFocusInit` (also `acceptFocusFrom{Left,Right,Top,Bottom}`).

## Loading

Controls are loaded per template: `GuiFramework` loads `<path>/js/<Name>Ctrl.js` and its CSS with
`utility.loadScript` / `utility.loadCss`, and each control file ends with
`framework.registerCtrlLoaded("<Name>Ctrl")`. That call marks the control usable
(`_controlsLoaded[name] = {isLoaded: true, nameCounter: 0}`) and, once every pending file has
registered, calls `_tmpltFinishedLoading()`, which starts a template transition. Loading a control
file outside a template load therefore also triggers that transition unless the call is
intercepted. `instantiateControl` refuses (logs a warning, returns `null`) a control that is not
marked loaded. `KeyboardCtrl` itself instantiates `ButtonCtrl` (backspace key).

## Use outside its template (confirmed on the unit)

- Loading the CSS and JS with `utility.loadCss` / `utility.loadScript` while a temporary
  `framework.registerCtrlLoaded` override marks `KeyboardCtrl` loaded (and does not call the stock
  function) leaves the current screen untouched; the stock function is put back afterwards.
- `instantiateControl("system", div, "KeyboardCtrl", {placeholderText, okBtnCallback,
  cancelBtnCallback})` in a plain fixed-position div (800 x 416 below the 64 px status bar) renders
  the full stock layout with its CSS; no dictionary is needed for a plain-text placeholder.
- `_btnClicked` updates `_inputStr`, `_caretPos` and `_inputSpan` at once. After
  `acceptFocusInit` the first key is focused; `cw` moves the focus forward one key, and
  `selectStart` + `select` types the focused key.
- `_inputSpan` (`span.inputSpan#inSpan`) is a plain container: an extra child span appended to it
  is drawn right after the caret, in its own colour, until the control next rewrites the text.
