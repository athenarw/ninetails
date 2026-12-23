# Changelog

## 0.2.1 (2026-12-22)
- Each window can set its own tab order: the profile's sort setting (as before),
  opened oldest → newest, or opened newest → oldest.
- Ninetails now remembers when each tab was opened, stored with the tab so it
  survives restarts and moves between windows. Tabs open before this version
  count from when Ninetails first saw them. The profile-wide "order opened" sort
  uses these times too (it used Firefox's tab numbers before, which reset on
  restart).
- Companion API: `ninetails:matchWindow` also reports which addresses are on the
  never-touch list, for any window, so ThirdEye can skip them everywhere.

## 0.2.0 (2026-12-17)
- Companion API for the ThirdEye add-on: ThirdEye can list your windows and
  ask whether an address is on a window's own list. Only ThirdEye's add-on ID
  is answered, and it never receives rules, profiles or the closed-tabs list.
  Catch-all windows (like Random) report no list of their own, so ThirdEye
  never treats "everything else" as permission.
  Only addresses are matched for companions; `title:` rules are ignored there,
  because any page can set its own title.

## 0.1.3 (2026-11-25)
- Simpler example profiles: three windows plus Random for Work and Personal;
  payment pages on the never-touch list; New Tab and What's New auto-close.

## 0.1.2 (2026-11-25)
- Auto-close can target Firefox pages such as `about:newtab`.
- Each window can close its tabs after they've been unused for a set time.
- Closed-tab list keeps the last 1,000 closures.

## 0.1.1 (2026-11-25)
- Random catch-all window, Zoom auto-close, one-click tidy (address-bar button,
  Alt+Shift+9, NinetailsTidy.exe), open or assign windows from settings.

## 0.1.0 (2026-11-25)
- First release: window rules, moving, duplicate closing, sorting, profiles,
  settings page and launcher.
