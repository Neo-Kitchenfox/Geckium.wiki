If you've been pointed to this page, it means you're using Mozilla Firefox 135 or newer on Windows, which features a design change that breaks Compact Borders.

As documented on https://github.com/angelbruni/Geckium/issues/419, a change by Mozilla was made in Firefox 135 and onwards that makes the native window borders now permanently show on Windows with absolutely no way to hide them on our side, which completely breaks Compact Borders visually due to Geckium expecting to only have its own custom borders instead.

The change can be traced to this Bugzilla bug report: https://bugzilla.mozilla.org/show_bug.cgi?id=1930292

# Solutions

## Keep using Firefox 135+

New versions of Geckium on Mozilla Firefox 135 and newer now detect this change and adjust Compact Borders to be square and gapless, as seen in Geckium's predecessor Silverfox, to account for the now forced Firefox window borders.

NOTE: Usage of Firefox is governed by its [Terms of Use](https://www.mozilla.org/en-US/about/legal/terms/firefox/), while forks are exempt from this.

![FIeH87f](https://github.com/user-attachments/assets/ba3e6ec4-a4dd-4feb-831e-e57098e9fb1c)

## Switch to Mozilla Firefox ESR

> [!NOTE]
_Mozilla Firefox 128 ESR will be supported [until September 16](https://whattrainisitnow.com/release/?version=esr#:~:text=Previous%20ESR%20branch%20is%20EOL)._

Mozilla Firefox ESR releases prior to Mozilla Firefox 140 predate this change and therefore do not have this issue whatsoever, remaining compatible with Compact Borders on Windows - you can get it from Firefox's website.

## Use an unofficial Firefox fork

Another situation is to use an unofficial Firefox fork such as those listed on https://github.com/angelbruni/Geckium/wiki/Compatible-Firefox-forks-with-Native-Windows-Titlebars-support - as long as the fork restores `chromemargin`, the fork will not have the issue and thus will be fully compatible with Compact Borders.

## Use Linux or macOS

Finally, you can also switch to Linux or macOS as, unlike Windows, these two alternative Operating Systems never had native window borders in Firefox, making Compact Borders fully compatible regardless of the version of Mozilla Firefox used for Geckium.

![image](https://github.com/user-attachments/assets/9c34fa6f-244d-407d-8dfc-f3db24b664b2)

This difference also plays a crucial role in allowing Firefox on Linux to have custom borders, such as a full AERO look for Mozilla Firefox when paired with https://gitgud.io/wackyideas/aerothemeplasma.
