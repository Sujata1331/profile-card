# Sujata Jha · Software Engineer

A personal profile and printable contact card for Sujata Jha, based in Bengaluru. The entire webpage lives in [index.html](index.html), including CSS, JavaScript, SVG artwork and the SJ favicon. It needs no libraries, build step or external assets.

## Open the card

Double-click `index.html` to open it directly. For consistent browser storage and clipboard behavior, run this command from the project folder with Python 3 installed.

```sh
python3 -m http.server 5173 --bind 127.0.0.1
```

Open the [profile](http://127.0.0.1:5173/) or the [test report](http://127.0.0.1:5173/?test=1). Press Ctrl+C in that terminal to stop the server. The preview URL works only on the computer running the server. For a public link, serve `index.html` on an HTTPS host.

## Requirements and implementation

| Requirement | How the page covers it |
| --- | --- |
| Personal profile | A round SJ monogram, name, role, location, bio and three skills appear on one card. The page title and description identify Sujata and her work. |
| Mobile-first layout | The card stacks vertically on phones and uses two columns when space allows. Container queries adapt to larger text. Contact details and skill descriptions wrap. |
| System, Light and Dark | A script in the head reads `sujata-profile-theme` before styles load to prevent a wrong-theme flash. System follows device changes. Tabs sync saved choices. If storage is blocked, the current visit still works. |
| Interactive skills | Click Java, React or SQL to highlight it and reveal Sujata’s description. Selecting another closes the previous line. Selecting the same chip again closes it. |
| Keyboard and accessibility | Tab moves through controls. Arrow keys change the theme. Enter or Space activates buttons, and Enter follows links. Focus outlines, expanded states, live messages and high-contrast styling provide feedback. |
| Contact links | Email opens the mail app. [LinkedIn](https://www.linkedin.com/in/sujata-jha-56a116242) opens in a separate tab with an accessible new-tab notice. |
| Save contact | Downloads `Sujata-Jha.vcf` in vCard 3.0 format with name, job title, city, country, email and LinkedIn URL. |
| Share | Supported mobile browsers open native sharing. Desktop browsers copy the link and show “Link copied”. If copying fails, the link appears for manual copying. Direct file visits share LinkedIn to keep local paths private. Test links omit the test flag when shared. |
| SJ logo | The green ring draws around the initials, S and J rise in sequence, and a sun-colored dot circles once and settles at the upper right. The 1.5-second animation plays on load and hover. Reduced motion shows the finished mark, which also serves as the favicon. |
| Motion | The card enters with a short fade and lift. Hover, chip press and skill reveal effects respect reduced motion. Hover effects require a hover-capable device. |
| Version control | Local Git commits track changes. Use `git log --oneline` to review the history. |

## Print a business card

Use Command+P on macOS or Ctrl+P on Windows or Linux. Choose portrait A4 or US Letter, set scale to 100%, and turn off browser headers and footers. Cut along the thin border for a 3.5 × 2 inch card. The print view uses dark text on white, shows the full LinkedIn address and keeps the name, initials, role, location, skills and email. It omits controls, expanded descriptions, decorative scenery and test results.

## Run the 14 built-in checks

Append `?test=1` to the page URL and load it. The report appears above the card. Each row shows **Pass** or **Fail**. Resize and reload to check a different width. Select **Return to profile** to leave test mode.

- Three checks verify the name, role and visible skills.
- Three apply the themes and check the resulting color scheme and saved value. A temporary key protects the normal preference. Blocked storage will cause these checks to fail.
- Four check opening and closing each skill and switching between skills.
- Four check the LinkedIn destination and new-tab setting, decoded vCard fields, control labels and horizontal overflow with skills closed and open.

The report uses the current browser and viewport. It does not open LinkedIn, download a file or write to the clipboard. Its label checks are basic safeguards. Keyboard and assistive technology testing still matter.

## Review and verification

The following checks were performed during development in Chrome. The development scripts are separate from the 14 checks shipped inside the page.

| Area | Evidence and fixes |
| --- | --- |
| Responsive layout | Tested 12 widths from 320 to 2560 CSS pixels, at 16, 24 and 32px root text sizes in both themes. Enlarged text previously caused 134px of overflow at 320px and clipped the tablet identity panel. Text-aware breakpoints and wrapping fixed both. The report now also checks overflow inside panels. |
| Interaction | Checked Tab, arrow keys, Enter, Space, visible focus, single-selection behavior, reduced motion and forced colors. Selected controls gained clearer high-contrast indicators. |
| Themes | Checked reload persistence, blocked storage and cross-tab changes. The storage listener reads the latest preference to avoid applying stale events. |
| Contact actions | Verified the downloaded vCard fields, clipboard feedback and timeout. Simulated the mobile share API and cancellation. Verified the exact LinkedIn popup URL with navigation intercepted locally after fixing same-tab behavior. |
| Test reliability | Tried deliberately broken name, vCard, label and layout variants in a temporary browser copy. Each produced a failure. Normal visits hide the report. |
| Finishing touches | Checked SVG favicon decoding, card entrance and hover effects with motion on and off. Reviewed single-page A4 and Letter print output with a dark theme, an expanded skill and test mode active. |

Phone and tablet checks used browser emulation. Physical phone contact import, native share menus, screen readers and physical printers still need device-specific verification.
