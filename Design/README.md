# Smart Education — Figma Import Package

## Open in Figma

1. Download `Smart-Education.sketch` to your computer.
2. In the Figma file browser, open **Create new → Import → Import from computer**.
3. Select `Smart-Education.sketch`, then choose **Open**. You can also drag the file into Figma's file browser.
4. Open the imported design. Use the Pages panel to switch between **01 Wireframes** and **02 Prototype**.

You do not need to install Sketch. Figma supports importing `.sketch` files and converts their artboards to Figma frames. This package is a Sketch interchange file, not a native `.fig` file.

Official instructions: <https://help.figma.com/hc/en-us/articles/360040514273-Import-Sketch-files>

## Included design

Both pages contain the same eight screens:

1. Student Login — **Student ID** and **Password**.
2. Teacher Login — **Teacher ID** and **Password**.
3. Student Registration.
4. Student Dashboard.
5. Browse Tutors.
6. Book Session.
7. My Sessions.
8. Tutor Dashboard.

The Smart Education name, English interface, original layout and existing content are retained. The wireframe page uses the original monochrome treatment. The prototype page uses the original grey-and-white palette with green, amber and red status indicators.

Text, backgrounds, borders, buttons and icons are stored as editable layers. The screens are not flattened screenshots. Main groups are named **Background**, **Sidebar**, **Header**, **Content** and **Footer**. The source uses Segoe UI fonts available on Windows; a missing-font prompt may appear if these fonts are unavailable to Figma.

## Files

- `Smart-Education.sketch`: the complete editable design for Figma import.
- `svg/wireframe/` and `svg/prototype/`: individual vector screens. To use an SVG, open a Figma Design canvas and drag it onto the canvas. SVGs are a backup import route; they do not contain prototype interactions.
- `previews/`: PNG references showing the original interface.
- `browser-preview/index.html`: the original clickable HTML demonstration. Open it in Chrome or Edge.
- `browser-preview/source.html`: its editable HTML, CSS and JavaScript source.
- `Prototype-Flow.md`: navigation reference for Figma prototype connections.
- `validation.json`: completed structural checks and verification limits.

## Prototype behaviour

The Sketch file includes navigation destinations for the existing login, registration, sidebar, profile and booking buttons. Figma may omit Sketch flow connections during import; reconnect them using `Prototype-Flow.md` if needed. Cross-screen links have not been verified inside Figma.

The prototype page preserves the visual design. HTML form validation, typing, filtering and booking state do not become Figma interactions through file import. The included browser preview retains the original interactive demonstration.

## Verification

The document, pages and metadata passed the official `@sketch-hq/sketch-file-format` 6.5.0 JSON schema checks. All 16 SVG exports were parsed and rendered in Chrome and compared with the original interface. The saved native drawing layers were also parsed for all 16 artboards. No screenshots are used as screen content in the editable file.

An actual import into a signed-in Figma account has not been tested. This is an initial design draft for review.
