# AppWise v2.0 - Local acceptance

Start `node server.js` in the AppWise folder and open http://localhost:3010. Use a fresh directory or a COPY of existing data. Test on desktop Chrome and F12 > Ctrl+Shift+M mobile emulation (390 x 844); use a real phone after private deployment for touch and installation.

| Test | Where | Expected |
|---|---|---|
| All five links | Home screen | Correct dashboards open; verify actual login/access separately |
| Add/edit | +, then Edit > tap test icon | Name, URL, icon and group save and persist after refresh |
| Reorder | Edit > drag an icon or arrow controls | Order changes; drag across a category moves it |
| Touch context | Long-press icon; desktop right-click | Menu opens, not the website |
| Categories | Edit > + Category, arrows, Edit category | Create, rename, reorder; deleting category keeps apps uncategorized |
| Collapse | Arrow below a category | Group collapses/expands |
| Duplicate / hide | Long-press menu | Duplicate creates copy; hidden app disappears; Edit > Show hidden restores access |
| Delete / undo | Edit > shortcut > Delete, Undo delete | Shortcut removed and restored |
| Favorite | Menu > Pin to favorites | Dock reflects selection |
| Appearance | Settings > Appearance & layout | Themes, icon shape/size, grid, groups, labels, wallpaper brightness/blur change after Save |
| Icon upload | Edit > upload PNG/JPEG/WebP | Uploaded icon visible; auto favicon uses fallback if missing |
| Search | Search apps | Matching names/URLs appear |
| Multiple URLs | Edit > optional addresses | Preferred address or explicit local/remote menu works |
| Recent/most used | Enable in Appearance, open a shortcut and return | Usage sections populate |
| Health | Settings > Check website health | Reachability result; private targets restricted unless allowed |
| Persistence | Refresh / restart Node | Settings and apps remain |
| Cross-device | Second browser or private window | Same saved configuration; no silent stale overwrite |
| Export/import | Settings | Export JSON, import a copy, verify saved apps |
| Security | Settings > Security & guest access | Password/PIN required after sign out; guest cannot edit; owner can sign in |
| Backup | Settings > Create server backup | New JSON backup under data/backups |
| Offline | On unprotected test instance, enable offline; refresh online, then simulate offline | Cached shortcuts appear; edits disabled; targets still require connection |
| PWA | Browser install menu on localhost or HTTPS | Standalone window where supported |

Use test shortcuts for delete and security. Keep the main launcher private until authenticated. Do not use a weak PIN for public access. 
