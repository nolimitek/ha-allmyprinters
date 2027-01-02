# Changelog

## 0.41.0

- New calculator under Costs (Pro): work out what a print costs you and what to charge, from a finished print, a model or by hand. Save it as a project or as a PDF.
- Timelapse studio: videos run smoothly and no longer stutter.

## 0.40.11

- The model picture on the printer card now fills up while printing. Before, it only changed after reloading the page.

## 0.40.10

- Klipper printers such as the Snapmaker U1: finished .gcode.3mf files could be uploaded but not started. The G-code inside is now sent, and a missing .gcode ending is added.
- If such a file was sliced for a Bambu printer, the app stops before sending and says so.

## 0.40.9

- iPhone: in long windows, such as editing a spool, the buttons at the bottom (Save, Cancel) were hidden below the edge. They are visible again.
- iPhone: date fields no longer stick out of the window.

## 0.40.8

- Nozzle and bed temperature can be entered for each spool. They stay when you only change the color of a catalog filament.
- Cancelled prints that were not started from AllMyPrinters now deduct the right amount (Klipper and Creality printers).
- Centauri Carbon 2: the app now says when too many apps are connected to the printer, instead of just "not reachable".

## 0.40.7

- Centauri Carbon 2: filament is now deducted for prints started from the Elegoo slicer or at the printer. A cancelled print only counts what was printed.
- New setting: turn off questions about spools at the printers. Your spool list stays (Settings → Spool management).

## 0.40.6

- Models with several plates: the overview and the print history show the plate being printed, not always plate 1.
- Finished files from Bambu Studio (.gcode.3mf) printed through AllMyPrinters: the filament is now deducted per slot.

## 0.40.5

- After the plate editor, the print page shows your edited plate and the slots you chose instead of the picture of the original file.

## 0.40.4

- Plate editor: give one copy or one part of a 3MF file its own color (files from Bambu Studio and OrcaSlicer).
- If everything on the plate uses the same slot, that slot is already selected when you print.

## 0.40.3

- Enter a changed access code, password or API key again right at the printer, for every kind of printer. The new one is checked before it is saved.
- When sending fails, the message says why and what to do.
- Restart Klipper from the message when it reports a shutdown or an error.
- Shared prints: short link, visible for 5 minutes after the print ends.
- Pushover: priority for problems and for everything else.

## 0.40.2

- With "Show printing printers as a slim line" turned on, clicking a printer opens its large card again.
- If a printer cannot be reached while sending, the message now says so and offers the connection check.
- Snapmaker U1 display: dragging no longer jumps to the corner.

## 0.40.1

- On the phone, the More menu is short and tidy: settings and help are one line each, and a back arrow at the top takes you up one level at a time.

## 0.40.0

- Groundwork for AllMyPrinters Pro in the Android app: a plan bought in the app will also cover the agents connected to it. Nothing changes for you until the app offers it.

## 0.39.1

- An STL or a 3MF that is not sliced yet now opens in the slicer instead of going to the printer.
- Elegoo Neptune 4: waits while the printer prepares a print, with a clear message instead of "SD busy".
- Klipper: if the web server of the printer is briefly unavailable, only the start command is sent again.
- Snapmaker U1 screen: scroll with the mouse wheel, by dragging or swiping.
- Shared prints on your own website: the embed code fills the whole page.

## 0.39.0

- Failure detection (spaghetti) is built in, no second container needed (beta): turn it on under Settings > Monitoring. The agent downloads the detection model by Obico once (about 200 MB, not part of your Home Assistant backups). It needs about 220 MB of memory while printing and briefly about 550 MB when it starts.
- Fixed: the menu of a slot was cut off by the card.

## 0.38.8

- New logo.

## 0.38.7

- New look "Light and Dark": big photos in the color of your filament, on computers and phones. It is now the default. The previous looks are still there: Settings > Appearance > Interface.
- Spools are color cards with a reel that gets thinner as the spool runs out.
- Print page: the steps follow one another, and after slicing you get an overview with preview, time, filament and cost.
- Spool labels: choose which spools to print and how many of each.
- Shared prints: the link can open on your own website (Pro).
- Timelapse studio: the preview shows the new format right away.
- Fixed: "Cancel" no longer deletes a model that has more files, and "When to print?" no longer says that the spool was not found.

## 0.37.4

- Anycubic Kobra X in LAN mode: the Files tab lists the files on the printer with picture, time and filament, and prints them without uploading them again. You choose the slot for every filament.
- Before a file on the printer starts, the agent also asks if the camera still sees something on the plate.
- Files on the printer: "Print anyway" is right below the warning.
- After "Upload only", a button opens the files on the printer. The text no longer mentions the Anycubic cloud.
- Flashforge: a clear message when LAN mode is off.

## 0.37.3

- Wrong material: the agent compares the material of the print with the spool or slot right before the start and asks if they don't match. This also covers finished G-code files, files on the printer and scheduled prints.
- Printers that don't report their filament: the Print page chooses the material of the assigned spool.
- Anycubic in LAN mode: a spool is taken out of its slot when the slot has been empty for about 30 seconds, never during a print.
- When a slot reports the material and colour of exactly one free spool, AllMyPrinters asks "Is this #5 …?" and one tap assigns it.
- Layer height: 0.3 mm added to the list.

## 0.37.2

- Smart plug with a Klipper printer whose Raspberry Pi stays on: after "Switch on", the agent restarts Klipper once if it has lost the connection to the printer board. The card shows "Starting" in the meantime. Other Klipper errors stay visible and are never restarted.

## 0.37.1

- Bambu Lab: if Developer Mode is off, you are told before anything is uploaded, with the steps for your printer model (P1 and A1 series are now detected too).
- Bambu Lab: if a print does not start, you see the printer's own reason. Uploads to the internal storage (P2S, H2, X2D) are retried, and a filament change in progress is waited for.

## 0.37.0

- Windows program only: failure detection (spaghetti) is now built in as a beta. Nothing changes for Home Assistant, here detection still uses Obico's own container.

## 0.36.5

- Labels: choose the address in the QR code. Empty = allmyprinters.com (the app scanner); with your agent's address a phone camera opens the spool right in the agent.
- Labels with logos: every logo grows to the same height (limited by the width), brands without a logo are printed just as large.
- Signing in after scanning a label opens that spool, and a signed-in browser stays signed in when a label is scanned with the camera.
- Security: links from other websites can only open the agent's pages. Before, such a link could trigger actions on an agent without a password.

## 0.36.4

- Snapmaker U1 with multiACE+ and its web interface: starting a print sends the file through multiACE's own preflight. multiACE matches every colour to a loaded spool, plans the swaps, loads the heads and starts the print itself. If a material is missing or the plan does not fit, nothing starts and AllMyPrinters tells you why. Without the multiACE web interface the print starts as before.

## 0.36.3

- Snapmaker U1 with multiACE+: every connected unit (ACE Pro, ACE 2 Pro, CFS Nano) shows up under Slots with its four slots (material, brand, colour, which head a slot feeds), temperature and humidity.
- Drying for multiACE units: start (temperature, duration) and stop right from AllMyPrinters.

## 0.36.2

- Expert settings: new field Max. print speed (mm/s) under Nozzle, temperature and speed. Enter the speed from the spool, e.g. 40 for most TPU; every printing move stays at or below it (needs AllMyPrinters Slicer 1.0.27 or newer). Like the temperatures it applies to this print only.

## 0.36.1

- Spool labels: a logo per brand. Upload it once under Logos per brand on the labels page (PNG or SVG, optionally turned black and white and trimmed); with Logo on under Content it replaces the brand name above the material. Brands without a logo keep their name.
- Smart plug via Home Assistant: Find sensors now works with a non-admin user. Home Assistant only allows the automatic search for admins, so the agent tries the usual sensor names and says so instead of reporting a wrong token.

## 0.36.0

- Spool labels: named templates. Save as template asks for a name; your templates are stored in the agent (the PC and the paired app see the same ones), appear at the top of the template list under My templates and restore sheet, label size, margins, gaps, layout and content. Saving with the same name replaces a template; templates can be deleted.
- Library, model search, contests and AI parts: at most six cards per row on wide screens.

## 0.35.9

- Printer page: the tabs (State, Control, Slots, Files, Maintenance, Setup) switch instantly; fresh printer data follows in the background.
- Library: the folder of a model is now picked from a list of all folders; New folder … opens a text field.
- Model search: at most six cards per row.
- Spool labels: new option Colour code (hex) next to the colour name, new layout Compact (text on top, QR code bottom right) and the template Filament swatch 40 × 30 mm.

## 0.35.8

- New optional look "Clear" under Settings → Appearance → Interface: light with orange accents, the Inter typeface and, on a computer, the menu at the top with the pages of each area in a column on the left. The current look stays the default; you can switch back at any time.

## 0.35.7

- Timelapse Studio: new choice Picture. Whole picture (now the default) keeps the entire camera image in 9:16 and 1:1 and fills the free space with a blurred copy, so the print is never cut off. Crop fills the frame as before.
- Slots: with hidden slots, the pictures of AMS/ACE/CFS units showed the spools of the next unit. Each unit now shows its own spools.

## 0.35.6

- Home Assistant plugs: add the plug's power and energy sensors (Find sensors fills them in) and the agent measures the real electricity cost of each print, like with Shelly and Tasmota.

## 0.35.5

- Label sheets print without the menu and start at the paper edge again, and the colour dots print in colour without background graphics.

## 0.35.4

- Before the first printer is added, the setup steps sit on a card like every other section.

## 0.35.3

- With one printer, Printers now opens its page directly.
- Bambu Lab X2D, H2D and H2C: our slicer uses the nozzle that the AMS slot is connected to, and the print file describes both nozzles. Printers rejected the earlier file with 0500-4046.
- Without a live picture you see your printer, not the model. The camera selection and the printer display are right below the picture.
- All pages use the same cards.
- Slicing on our server: the agent shows how many slices are left today.

## 0.35.2

- Computer: one menu instead of two side by side. The pages of an area expand below its name, and every page gets more room.
- Print: the shortcuts to finished G-code and to the plate editor are now buttons next to the title.
- The tabs on the printer page match the rest of the design.

## 0.35.1

- Phone: the More menu is now a short overview with tiles, and every settings group opens its own list.
- Settings: an overview with tiles for every page.
- Print: the model is shown in 3D, also when your library shows photos.
- All pages use the full width of large screens, and Locations shows all spools.
- Labels: the preview no longer ends halfway through the list.

## 0.35.0

- New interface: areas on the left (Print, Printers, Models, Filament, Workshop, Settings), each with its own pages. Every printer has its own page, and every setting has its own page. You can switch back to the previous view in Settings → Appearance.
- Library: choose between the photo from the platform and the 3D model. Your own photo always comes first.
- Spool management can be switched off. Nothing is deducted then, and printers only show the color and material of their slots.

## 0.34.2

- Spool labels: all labels on a sheet use the same text size. Long brands, materials and colors wrap.
- Spools: add as many colors as you need with “+”. Editing a spool with three or more colors keeps all of them.
- Docs: which Klipper macros load and unload filament.

## 0.34.1

- Long color names are no longer cut off after 50 characters. Spools picked from the catalog get their full name back.
- Storage locations: long names wrap, and spools are shown in their real color.

## 0.34.0

- Claude and ChatGPT show cards from AllMyPrinters: workshop, print preview, model search, help after a failed print (Pro).
- AI parts: parts designed with AI keep their versions and get sliders for their dimensions (Library, Pro).
- Anycubic Kobra X: files from OrcaSlicer now tell the printer how much to purge on color changes. The purge amount can be adjusted.

## 0.33.1

- Spool labels: printing from a browser no longer prints the search field, so labels start at the top of the sheet again. The costs PDF is fixed as well.
- My spools: long color names wrap and stay readable in tiles and list instead of running out of the card.

## 0.33.0

- Printer errors (Bambu Lab): the printer card shows the error in your language with the buttons from the printer (Resume, Abort, OK …) and a help link.
- First layer: adjust the Z offset while printing (Klipper, Creality K1/K2, Flashforge AD5X) and see the bed mesh as a coloured map (Klipper, Creality).
- Filament (⋯ menu): load and unload in one dialog with progress – Snapmaker U1, Klipper with load/unload macros, Bambu Lab AMS + external spool, Creality CFS, Elegoo Centauri Carbon 2, Flashforge AD5X.
- Compact printer card: long names are no longer cut off.

## 0.32.4

- Print requests: info sections on your request page (for example payment options with text, link and a QR code image). Customers expand them.
- Print requests: offer a model with several plates as one item.
- Spool labels: 4 × 6 in and custom sheet sizes.
- Remote access: reconnects faster after the app was in the background.

## 0.32.3

- Model search: on a model page, go to the next or previous result with the arrows at the top right, by swiping on a phone or with the arrow keys on a PC.
- Print requests, Design page: the embed code makes the request page grow with its content in your website.
- Model page on a PC: buttons no longer stick out on the right.

## 0.32.2

- Print requests, Design page: when the agent is opened via http://, a clear hint with an “Open page” button replaces the preview that said “This browser is too old”.
- Design page: cards no longer slide under the preview on medium-wide windows.

## 0.32.1

- Snapmaker U1: a spool linked to the chips of two heads no longer jumps between the heads; choosing or removing a spool by hand sticks.

## 0.32.0

- New request page (AllMyPrinters Pro, Requests): catalog cards with photos, description and fixed price, a detail view with gallery and colours, several models in one request, a page designer with logo, cover, accent colour, delivery, prices, fields and legal links, a catalog editor, embedding on your own website and a report link for visitors.

## 0.31.1

- The AllMyPrinters phone app (Android and iPhone) paired with this agent now also shows the plate editor (text, shapes, measure, cut, per-part settings, best orientation), the quick search, "Offer on my request page" and "Hide slots". The app keeps its familiar layout.

## 0.31.0

- Plate editor: print settings per part (fine, strong or your own infill/walls/layer height) and bed adhesion per part (brim or mouse ears).
- Plate editor: add shapes – as a part, as a hole cut out of a part (e.g. for a screw) or as "more infill" that makes a spot solid.
- Plate editor: measure (corners and edges snap), cut a part at any height (optionally with pin holes and pins to print along) and "find best orientation" with the overhangs shown in red.

## 0.30.3

- Print requests: the catalog on the request page gets folders (from your library, changeable per model) and a search, up to 200 models. Customers can also type their own colour next to the colours in stock.
- Fix: the web interface could get stuck on “Loading …” after opening it several times in the same browser tab.

## 0.30.2

- Print requests: give each catalog entry its own title and each plate of a 3MF its own photo, so customers can tell variants apart.

## 0.30.1

- Hide slots you do not use – one by one or a whole unit (for example the built-in holders of a Kobra X when ACE units are connected). Hidden slots no longer show up in the spool row, the slot list or the color assignment for printing.

## 0.30.0

- Print requests: offer models and single plates from your library as a catalog (with the photo of the print first), customers choose a color per filament, and shipping can be offered with its own cost next to the print price.

## 0.29.0

- Plate editor: add text (four fonts, with a sign, tag or round base), put text on a model in its own color, change the color by height on printers with several heads, fill the plate with copies and split files with several bodies into parts.

## 0.28.1

- Find models on a computer: the filter column is gone. Platforms, sorting, price and area are buttons above the results that open a small menu, your library and collections are in the sidebar under Find models, and the results use the full width.

## 0.28.0

- New navigation when you open the agent in a browser: on wide screens a sidebar shows the sub-pages of the area you are in (printers, spools, library views and folders), tablets get a slim bar, phones keep the bottom bar.
- Quick search (Ctrl K or /): commands, printers (also light on/off), spools, your library and models on 3DSEARCH in one place.
- Shared prints: an optional title for viewers instead of the file name, changeable later; all active links in Settings → Agent.
- Security: without a password, the agent only answers when it is opened by an address from your home network (IP, homeassistant.local, .lan/.home names, Tailscale) and refuses requests from other websites. Opening it from the Home Assistant sidebar is not affected. If you open it through your own domain, set a password.
- Safer handling of ZIP and 3MF files, storage limits for print requests, Discord notifications no longer trigger @mentions.

## 0.27.1

- Print requests: customers can send a link (Printables, MakerWorld, Thingiverse …) instead of a file. You open the link, download the model and add the file to the request – then you get the price suggestion and can print or queue it as usual.
- Request details show small files in KB instead of „0.0 MB“.

## 0.27.0

- Add-ons (AllMyPrinters Pro, off by default – Settings → Add-ons):
- Take print requests: your own link and QR code (optionally allmyprinters.com/r/your-name), customers upload a file and pick quantity and colour, you send a quote and they follow status and camera – end-to-end encrypted, stored encrypted for up to 7 days while the agent is off.
- Real cost per print: filament, electricity (measured with a Shelly or Tasmota plug) and wear, per print and per month, CSV or PDF.
- Timelapse studio: a video after every print (9:16, 16:9, 1:1) with name, time, filament and progress bar.

## 0.26.9

- Connection doctor: “Why offline?” on the printer card (and “Check connection” in the ⋯ menu) checks network, smart plug, port, a new IP address and access step by step, says in one sentence what to do and fixes a new IP with one tap.
- Share a print by link (AllMyPrinters Pro): family or customers watch progress, time left and the camera picture at allmyprinters.com/s/ – no sign-in, no control, end-to-end encrypted. Until the print is done, or 1 h / 24 h / 7 days; end it any time.

## 0.26.8

- Spools from the chip (Snapmaker U1): load a spool with a chip and the agent puts it in that head. If it is not in your stock yet, it is created from the chip (brand, material, colour, weight) as a full spool, with Undo on the slot. Can be turned off in Settings, Spools.
- Different spool loaded? If the printer reports another material or colour than the spool you assigned, the slot says so and offers Change spool (all brands).
- Colour dots in the slot list when printing in several colours.
- Smart plug for each printer (AllMyPrinters Pro): Shelly, Tasmota or Home Assistant. Switch it from the printer card and let it turn off after the print once every nozzle is below 50 °C (never during a print, not after a cancel). In this app the Home Assistant address is filled in for you; you only need a long-lived access token.

## 0.26.7

- Snapmaker U1 screen: with the paxx12 Extended firmware and Remote Screen turned on (firmware-config, Web, Remote Screen Access), the printer menu shows Screen. It shows the printer screen live, and tapping the image taps the printer. Free, no AllMyPrinters Pro needed.

## 0.26.6

- Import your 3DSEARCH collections once, from a file: Models, Your library, Import from 3DSEARCH. Download the file on 3DSEARCH, choose it in the agent, and every collection becomes a collection in your library with its models bookmarked. AllMyPrinters does not connect to your 3DSEARCH account.

## 0.26.5

- Bambu Lab: a finished .gcode.3mf that holds a single plate other than plate 1 now starts – AllMyPrinters tells the printer the plate that is in the file (before, it always asked for plate 1).

## 0.26.4

- Snapmaker U1 with the original firmware 2.1.2: the camera showed a still image. AllMyPrinters now wakes the camera and keeps it awake, so the picture moves again; if the printer stops sending new pictures, you see a note instead of LIVE.

## 0.26.3

- Failed print starts: the anonymous print-start report now includes the technical reason (connection state, error code of the printer), still without addresses or file names.
- Daily slicing limit of our slicer server: the message now says what you can do - upgrade to AllMyPrinters Pro or use your own slicer with Docker.

## 0.26.2

- Elegoo Centauri Carbon 2: file names are reduced to letters, digits, dot, dash and underscore (at most 60 characters) before uploading, so the printer does not reject the upload.

## 0.26.1

- Pushover as a notification channel (AllMyPrinters Pro), next to Discord, Telegram, ntfy, email and webhook – with high priority for errors and an optional camera picture.

## 0.26.0

- A fresher look: tabs and a queue card on My printers, a tidier library and model page, storage locations with photos and clearer print options.
- Filament catalogue that keeps itself up to date (SpoolmanDB, more than 12,000 filaments): it shows its date and updates with “Update now” or automatically once a day.
- Catalogue list in the same style as your spools, with materials as chips and a switch “Only what I have”.

## 0.25.3

- Temperatures: in the printer card, open “Temperature, fans & light” and tap Nozzle, Bed or Chamber to set a new target right away – also during a print. The printer’s maximum is respected.
- Skip objects: if one part comes loose, skip just that part and the printer keeps printing the others (Klipper and Creality K1/K2; the file has to be sliced with object labels).
- Sort and group printers: “Sort” above your printers – change the order and put printers into groups such as “Workshop” or “Basement”.
- Macros explained: known macros get a short explanation in your language; risky ones are marked and ask again before they run, internal ones are listed separately.

## 0.25.2

- Bambu Lab P2S, H2D, H2S, H2C and X2D: printing no longer needs a USB stick. Without a stick, the agent puts the file into the printer’s internal storage over your home network and starts the print from there. With a stick inserted, the file goes to the stick as before.
- If the printer’s internal storage is full, you now get a clear message: delete old files on the printer or insert a USB stick.

## 0.25.1

- The Docker image – and with it the Home Assistant app – now runs on Node.js 24 instead of Node.js 20, which no longer gets security updates. The Windows agent already ran on a newer Node.js.

## 0.25.0

- AI assistant (AllMyPrinters Pro): Claude, ChatGPT and other AI programs can connect to your agent through MCP (Model Context Protocol). They see your printers, camera pictures, spools, print history and library, and find models on 3DSEARCH. Settings → Printing → AI assistant.
- The AI can design parts for you: it writes OpenSCAD, AllMyPrinters renders it and sends back four views, size, weight and printability checks (floating parts, overhangs, fits on your printers). In Claude and ChatGPT you can turn the part in a 3D preview. Designs can be saved to your library.
- If you allow it, the AI can also prepare prints (slice and show a preview with time and filament), start them or put them into the print queue, and pause, resume or stop a print – always after asking you first. The empty-plate check stays on.
- From anywhere: add https://allmyprinters.com/mcp as a custom connector in claude.ai, the Claude app or ChatGPT and sign in with a code from your agent (needs “Access from anywhere”). In your home network, Claude Code, Claude Desktop, LM Studio and others connect directly with a key.
- Live camera views in the browser on your home network: with more than five live views open at the same time (for example your own RTSP cameras on many printers), the sixth and further stayed empty. The live video now comes over a WebSocket, so all of them play.

## 0.24.36

- Failed-print detection: if the camera gives no picture (for example because it is busy), it now waits longer between attempts – 30 seconds, growing to 5 minutes – instead of asking the camera again every 10 seconds.
- Anycubic cameras (e.g. Kobra X): the agent no longer restarts the camera while it is already streaming it (live view, Home Assistant, failed-print detection). This could leave the camera “busy” until the printer was restarted.

## 0.24.35

- Your own cameras (AllMyPrinters Pro): add up to four extra cameras to each printer under ⋯ → Cameras – RTSP (e.g. Tapo), MJPEG or snapshot addresses. Choose one as the default view; it is then also used for monitoring and in Home Assistant. A short guide for Tapo cameras is included.
- Camera on devices that can’t play H.264 video, e.g. the iPhone or the device tab in OrcaSlicer: the agent now turns the video into still frames, so the camera picture shows there as well.
- Remote access (allmyprinters.com/web): if your agent’s page loads only partly (text without layout), it now reloads once by itself and otherwise shows a hint with a “Reload” button instead of a bare page.

## 0.24.34

- Print queue (AllMyPrinters Pro): a model you slice in AllMyPrinters can now also be queued on printers of a different model. Tick them under “Add to queue” – the agent slices a version for each printer model in the background, with the same settings and the filaments you picked in the slicer, and each printer prints its own version. The queue page shows the state per model: being sliced, ready, or why it doesn’t fit (e.g. too many colours or model too big for the bed).
- Slicing for the queue runs in the background and never blocks your own slicing.
- Scheduled start: switching to “Finish at” now keeps the start time and shows the expected finish time, instead of an error for prints longer than about an hour.

## 0.24.33

- Print queue (AllMyPrinters Pro): add jobs – also several copies – and the agent starts them from top to bottom on the next free printer with matching filament, picking the slots itself. After each print the printer waits until the plate is clear: tap “Plate is clear”, or let the camera detect it with a reference image of the empty plate (Monitoring). New page under Printers → Queue: reorder, hold, print once more, pause a printer.
- “Start later” and “Add to queue” are now also available after slicing (STL, 3MF, library models, plates, editor) – in step “Send to printer”, right above the buttons. The slot assignment from the slicer is kept for the scheduled start.
- A print can now be scheduled or queued while the printer is still printing or switched off – the agent checks at start time.
- “Finish at” after slicing works back from the correct print time.

## 0.24.32

- More notification channels (AllMyPrinters Pro): besides your phone, the agent can send print events to Discord, Telegram, ntfy, email (your own SMTP server) or any webhook – with a camera image if the printer has a camera. Each channel has its own language and events. Set up under Settings → Notifications; messages go straight from your agent, not via allmyprinters.com.
- Scheduled start (AllMyPrinters Pro): in the print dialog, “Start later” starts a print at a chosen time – or “finish at” works back from the estimated print time. The agent keeps the file and only starts if the printer is free and the plate is clear; otherwise you get a notification. Scheduled prints show on the printers page and can be cancelled there.

## 0.24.31

- Print from your slicer (AllMyPrinters Pro): OrcaSlicer, PrusaSlicer and slicers based on them can send files straight to any printer in AllMyPrinters – also to Bambu Lab, Anycubic, Elegoo and Creality. The agent answers like an OctoPrint server; every printer gets its own API key under Settings → Printing. Files go into the library (folder “Slicer”), and “Upload and print” starts the print right away and books the spool.

## 0.24.30

- Internal preparations for later features. Nothing changes in use.

## 0.24.29

- Internal preparations for later features. Nothing changes in use.

## 0.24.28

- Adding a printer by its address: if no printer answers, the app now says whether nothing answers at that address at all (wrong IP address, or the device is on another network such as guest Wi-Fi, a VPN or mobile data) or whether a device answers that is not a printer the app knows (on Anycubic and Bambu Lab printers, turn on LAN mode). Before, the message only mentioned Klipper.
- Report a problem: if you haven't added your printer yet, you can now enter its brand and model.
- Report a problem: the log now also shows what the camera did (sources found, first picture, picture stalled, closed without a picture), without any addresses. This helps us find camera problems.

## 0.24.27

- Klipper printers (for example Snapmaker U1): when a file with the same name was sent again, for example another plate of the same 3MF, the printer card kept showing the picture and remaining time of the earlier file. The app now reads them fresh for every new print and after every upload. The same goes for the list of files on the printer and the grams used for the “Enough filament?” check.

## 0.24.26

- Adding a printer by hand: if what you typed is not an address (for example plain text or a broken IP), a remote-access address such as OctoEverywhere or Obico, or a name that reaches no printer, the app now says so and what it needs instead: the printer's IP address on your home network.
- Sending a print: after a short connection hiccup the app now tries once more by itself, but only if the printer is reachable and not printing, so a print never starts twice.
- Camera: if the picture is already open in another app (for example the manufacturer's app or a slicer) and the printer allows no more viewers, you now see “The camera is busy” instead of “No camera”. Close it there and the next try finds the picture right away.
- Bambu Lab: if the printer does not answer the start or developer mode is off, the message now says where to find LAN Only and developer mode on your model (Settings › WLAN on P1/A1, Settings › Network on X1/H2/P2S) and links to the guide.
- Snapmaker U1: with flow calibration on, only one head was calibrated when a print used several heads (for example two objects in two colors). The app now tells the printer which heads the print uses, so every one of them is calibrated.

## 0.24.25

- Cameras: a new page shows the live view of every printer at once, with name, status and progress under each picture. Problems such as a print error or an empty spool are marked in red. Tap a picture for full screen and pinch to zoom. Open it from the camera button next to “My printers” or from the menu under the title.
- Home screen: in Settings → General you can now choose what “My printers” shows. Spools on the printer cards can be folded into one line with the colors, per printer or for all, and printing printers can show as a slim line with progress and time left. Paused prints stay open.

## 0.24.24

- QIDI Box: a slot that holds filament the printer doesn't name now shows “not reported” and can get a spool, instead of looking empty.
- QIDI Q2 without a QIDI Box (or with the box switched off) showed 4 boxes with 16 empty slots, and no spool could be assigned. It now shows one spool, like any single-head printer.

## 0.24.23

- Camera in full screen: zoom in with two fingers, or with the mouse wheel in the browser, and drag the zoomed picture around. A tap still closes full screen, and leaving full screen resets the zoom.

## 0.24.22

- Bambu Lab: if the printer reports no USB stick or SD card, the printer card now shows a note too, not only the print view. Printing from the app needs a storage medium in the printer (FAT32 or exFAT).
- Anonymous print start report: when a start fails, the technical reason is now also included for errors that come straight from the connection (for example “not connected” or an FTP reply). Still without addresses or names.

## 0.24.21

- iPhone and iPad: tapping a text field no longer zooms the page in. Before, the bottom bar could slide half out of view while scrolling, and the cursor in “Report a problem” sat next to the text.

## 0.24.20

- Snapmaker U1 with original firmware: if the printer stops sending new camera images, the live view says so instead of showing “LIVE”.
- Flashforge: if the printer refuses a print, its exact answer is included when you report a problem.
- Printing on Elegoo, Bambu Lab, Anycubic (LAN) and Creality printers: if the connection drops after the upload, we reconnect and then start the print. Before, it could fail with “IllegalStateException”.
- The log sent with “Report a problem” no longer contains an address typed in while adding a printer.

## 0.24.19

- Spool history: entries you made yourself (logged by hand, weighed) can be deleted. The remaining amount is recalculated; if the spool was weighed or set later, that value stays.
- The “Weigh” button and weighed entries now show a scale. The old icon looked like a trash can.
- Flashforge: the check code can contain letters. On phones the field only offered the number keypad.

## 0.24.18

- Klipper printers with several cameras (e.g. Snapmaker U1 with paxx12 and a USB camera): choose the camera below the live view. The choice is remembered per printer on this device.
- Settings → About links to the open-source licenses. The Docker image now includes THIRD-PARTY-NOTICES.txt.

## 0.24.17

- iPhone/iPad: “Add files” in the library greyed out STL, 3MF and G-code files and only offered ZIP. You can now pick all of them.
- Phone: with two or more printers, the ⋯ menu of a printer opened outside the screen. It is now at the top right of the card and always stays on screen.

## 0.24.16

- Klipper (e.g. Snapmaker U1): the remaining time follows the real speed. If you change the print speed during a print, the display no longer shows hours left at 99 %.

## 0.24.15

- Klipper: run your own macros from the printer card. Choose under ⋯ → “Macros and switches” which ones appear as tiles under Controls – macros ask before they run and never run during a print.
- Klipper: switch output pins (e.g. a relay) that are not lights. Choose them per printer, give them a name, and allow switching during a print per pin.

## 0.24.14

- Ready-made G-code: choose the slot before printing – Snapmaker U1 (from the library and from “Files on the printer”) as well as Bambu Lab, Anycubic, Creality and Elegoo printers with several slots.
- Library: printing something again preselects the slot used last time (same printer, same material loaded).
- Bambu Lab: the print view tells you beforehand if the printer reports no USB stick or SD card; for ready-made G-code it now also shows if Developer mode is off.
- Bambu Lab: clearer messages if the printer does not respond to the start (Developer mode) or if the storage is missing, full or not formatted as FAT32/exFAT.
- Snapmaker U1: ready-made G-code from the library always started with slot 1.

## 0.24.13

- Slots that are loaded but whose material the printer does not report (e.g. Snapmaker U1 heads without an RFID tag, AFC and Happy Hare) now show “Filament not reported” with an assign button instead of “empty”.
- Phone and tablet: the × of the spool page was hidden behind the header – you can close it again.
- Slots: the “+” on an empty slot did nothing – it now opens the dialog to assign a spool.

## 0.24.12

- “Support ☕” in the More menu when you use AllMyPrinters in the browser (agent on PC, Docker or Home Assistant, allmyprinters.com/web): it opens allmyprinters.com/donate, where you can buy me a coffee if you like the app. Completely voluntary – the Android and iPhone apps don’t show it.

## 0.24.11

- Plate editor with several plates: when the parts don’t fit on one plate, they are spread over new plates automatically – when opening the editor and with “Arrange all”. Tabs above the bed switch between the plates (on the phone a drop-down list).
- Move a part to another plate or to a new one (select the part → “Plate”), or add an empty plate with “+” and fill it from the library.
- Print plate by plate: “Print plate 1” sends only the parts of that plate; back in the editor the plate is ticked off and the next one is shown. Saved plates keep the plate of every part.

## 0.24.10

- Klipper/Moonraker printers on a smart plug (Moonraker power devices): the printer card shows “Powered off” with a “Switch on” button, and the power switch sits under “Controls” next to fans and lights. Switching off asks first and is not possible during a print.
- Printing to a printer that is switched off: the agent switches it on, uploads the file in the meantime, waits until Klipper is ready (up to 90 s) and then starts the print. This also works for “Files on the printer”.
- “Power off after print” (printer menu ⋯ → “Power switch”): after a finished print the printer is switched off as soon as the nozzle is below 50 °C. There you also choose which device powers the printer if Moonraker lists several.
- Klipper printers whose Klipper service is stopped (e.g. bound to the power device) now show “not ready” instead of “not reachable”.

## 0.24.9

- The anonymous print start report now also says which platform the agent runs on (Docker, Windows, Home Assistant) – no other new data.
- Klipper printers: the printer model read from a G-code file could become a settings line such as “printer_structure undefine” when the slicer left the printer profile name empty. The model is now read correctly, and a wrongly saved name is detected again.

## 0.24.8

- Snapmaker U1: unload filament from the app, head by head – printer menu (⋯) → “Unload filament”, pick head 1–4 and tap twice. The printer heats the head and pulls the filament back; the app shows the progress and tells you when to pull the filament out. Not possible during a print.

## 0.24.7

- Delete files on Klipper printers: timelapse videos and G-code files on the printer can now be deleted right from the app (tap the bin twice). Both lists show how much space is left on the printer.
- Snapmaker U1: the timelapse list explains that the printer still needs a few minutes after the print to put the video together.

## 0.24.6

- Library: a model can now hold several files. Open a model and use “Files of this model” to add STL or 3MF files from your device or attach entries that are already in your library. The extra files don’t show up as separate cards, follow the model into its folder, and “All on one plate” opens them together in the plate editor.

## 0.24.5

- Expert settings in the print view, rearranged: groups you can open and close with a summary of the current values, a row showing everything changed for this print (× resets it), quick buttons for layer height and infill, +/− for walls and layers, and rarely used options under “Fine-tuning”. Profiles: save and import now sit behind the ⋯ menu.

## 0.24.4

- Phone: the Models tab now asks whether you want your library or to find models – so your library is one tap away from the bottom bar.
- Bambu Lab: if the printer doesn't confirm a print start, the app asks for its full status and waits a bit longer before giving up.
- When a print start fails, the anonymous print start report now includes a short technical reason (printer states or an error term – never addresses or names), so we can find the cause faster.
- Phone filter for model search: the platform list is collapsed like on the computer.
- The live camera picture is centered on wide screens.
- Phone filter: “Paid” in the price filter is no longer cut off.

## 0.24.3

- 3MF files that switch filament by height (HueForge prints): the library card now shows a colored picture drawn from the model, instead of the all-black picture Bambu Studio saves in the file. Files already in your library are updated once in the background when you open the library.
- Parts you deleted or hid in the plate editor no longer show up again in the print view, and they are always left out when slicing.

## 0.24.2

- Timelapses from the printer: “Timelapses” in the printer’s ⋯ menu lists the videos your Klipper printer recorded (Snapmaker U1, or any printer with moonraker-timelapse), newest first. Watch them right in the agent, also on the go, and save them. Broken recordings (for example after a cancelled print) show a hint instead of a black picture.

## 0.24.1

- 3MF files that switch filament at a certain height (Bambu Studio / OrcaSlicer, typical for HueForge prints) are now recognised as multicolor: the library preview shows the colors by height, and the print view says “multicolor” and goes straight to assigning each color to a slot or head. With our slicer from 1.0.16 the printer then switches to the assigned filament at the right height.
- Creality K2, Hi and newer K1C/K1 Max camera (WebRTC): the app now tells the printer its real Wi-Fi address instead of a hidden “.local” name, like Creality Print does. If the picture still does not come up, the log says exactly why (connection, codec, playback).

## 0.24.0

- Every print file is checked for typical mistakes before it is sent – for example a tool change that heats the wrong head, or printing outside the bed. Works with our slicer, your own slicer and ready-made G-code. Only the result (which checks flagged something and how often) goes with the anonymous print start report, never the file.
- Report a problem right from a print error – the printer and the error message are already filled in.
- Bambu Lab: printing is no longer blocked in advance because of developer mode (the status was wrong on some models, e.g. H2C). If the printer really refuses, you now get a clear message on how to turn on LAN Only and Developer mode, and the print dialog shows the hint next to the printer.
- G-code view: send errors are shown as readable messages instead of codes such as “devmode”.

## 0.23.1

- Filament catalog updated from SpoolmanDB – now with Snapmaker (e.g. SnapSpeed PLA, the spools that come with the U1) and many more filaments.

## 0.23.0

- Snapmaker U1: choose bed leveling, flow calibration, vibration compensation and timelapse before printing – the app sends your choice to the printer right before the start (bed leveling is on by default).
- Snapmaker U1 camera: with the original firmware the app wakes the camera and shows a live picture (about one frame per second); with the Extended firmware it uses the real MJPEG stream.
- Prime tower on or off in the expert print settings (needs AllMyPrinters Slicer 1.0.14 or newer).
- Home Assistant: smooth live camera (video stream for Anycubic and Bambu X1, full-rate MJPEG for the others).
- The Wi-Fi search finds printers that are busy printing more reliably (a second, slower pass for Klipper printers).
- Snapmaker U1 is shown as “Snapmaker U1” instead of “lava” – printers added earlier are renamed once, names you chose yourself stay.
- Report a problem now asks for your email address so we can reply.

## 0.22.0

- Files on the printer: on Klipper printers, the ⋯ menu of the printer card lists the G-code files already stored on the printer (with preview, print time and weight) and starts them directly – after checking whether the loaded spool is enough.
- Spools of the same filament are stacked in one row with the number of spools and the total remaining; open it to see each spool with its number, location and when it was last used. This replaces the “Group: Filament” option.
- Second color for a spool, for dual-color filament.

## 0.21.0

- New layout for Printers, Spools, Library and History, on the phone and on the PC: printer cards show fans & light, the slots as tiles and the last print at a glance, with Print · Camera · Control in one row; spool figures sit in one card with “almost empty” behind a button; the library has a single “Plate” button and file-type chips; history rows are named after the print, with spool and printer below.
- Scan a spool’s QR code right in the “Assign spool” dialog.
- Already-sliced 3MF files (.gcode.3mf from Bambu Studio or OrcaSlicer) go straight to the printer instead of being sliced again.
- Snapmaker U1: every head can be chosen when slicing – before, only head 1 was selectable. A single-color print heats and primes the chosen head right from the start.
- Heads or slots that the printer reports without a material (for example U1 spools without an RFID chip) use the material of the spool assigned in the app; without one, you pick the material in the print view.
- The AllMyPrinters slicer now runs OrcaSlicer 2.5.2.
- Agent: “Save as” now downloads the file only on the device that asked, not on every open page – and the file no longer goes missing before the download starts.
- The G-code view showed “Time format” instead of “Print time”.

## 0.20.0

- Print object by object: when every part on the plate has its own single color (for example two cubes, one red and one white), the print view suggests printing one part after the other. There is no color change on every layer any more, so the print is often much faster and wastes far less filament. One tap turns it on just for this plate; if the parts don't fit with the spacing the print head needs, you get a clear message instead of a slicer error.

## 0.19.6

- Settings → General: time format – automatic, 24-hour or 12-hour. Automatic uses 24-hour as soon as the app language or the device region does, so an English app in Sweden no longer shows AM/PM for the expected finish time.
- Anycubic Kobra X (LAN mode): pause and stop from the app now reach the printer – the app sends the printer's own task id (the Kobra X ignored both before, only resume worked). The fan control uses it too.
- Agent in the Android app: a file shared into the app (“Share” / “Open with”) is now sent to the agent first, so adding it to a bookmarked model no longer ends in “Upload failed”.
- Anycubic in LAN mode (Kobra X, Kobra S1, Kobra 3 …): prints started on the printer or sent from Anycubic Slicer Next are now deducted from the spool instead of showing “Finished · no filament data”. The printer reports how much filament it actually pushed; with the ACE or the Kobra X feeder the usage goes to the slot that was feeding, and a cancelled print counts only what it really used.

## 0.19.5

- Library: add a ZIP file (e.g. the “download all” ZIP from Printables or Thingiverse) – the app unpacks it and puts every STL, 3MF and G-code part into one folder named after the ZIP. Images and text files are skipped.
- Flashforge Creator 5 / 5 Pro: the “still in testing” note is gone – printing is confirmed on a real Creator 5 Pro (head 1, another head, two colours, without levelling). The other Flashforge models keep the note.
- Flashforge Creator 5: the complete project file is only downloaded from the slicer when it is really needed (a tool printing from a different head).
- Slicing: the loading circle no longer stutters while the slicer is working.

## 0.19.4

- Flashforge: "Level the bed before printing" is now a checkbox in the print screens (on by default). Until now the app always asked the printer to level.
- Flashforge Creator 5 / 5 Pro: when every tool prints from its own head, the app sends plain G-code again – this way is confirmed on a real Creator 5 Pro. The complete project file (0.19.3) is used when a tool prints from a different head.

## 0.19.3

- Flashforge Creator 5 / 5 Pro: prints sliced in the app are now sent as the complete project file (.3mf with the G-code inside), exactly as the Flashforge slicer sends them, with the filament-to-head map always included. Needs AllMyPrinters Slicer 1.0.11 – the default slicer already has it; update your own slicer container if you host one.
- Flashforge Creator 5 / 5 Pro: further attempt to fix prints that the printer accepted but never started.

## 0.19.2

- Flashforge: the print screens now show that Flashforge support is still in testing – please check on the printer that a print really starts.
- Flashforge Creator 5 / 5 Pro: when every tool prints from its own head (tool 1 from head 1 …), the app now sends plain G-code instead of a packed .gcode.3mf.
- Flashforge Creator 5 / 5 Pro: a packed .gcode.3mf now carries the full slice information Flash Studio writes (all four heads, filament-to-head map, layers).
- Flashforge Creator 5 / 5 Pro: attempt to fix prints that the printer accepted but never started (it stopped responding for a few minutes).

## 0.19.1

- Elegoo Centauri Carbon 2: new switch “Level bed before printing” when printing from the app. Untick it to skip the full bed probing, the same as ElegooSlicer’s “Auto bed leveling” box. The app remembers your choice per printer.
- Setup checklist: the spool steps are now marked “Optional” – printing works without setting up spools.
- Elegoo Centauri Carbon 2: every print started from the app levelled the bed first, even with a saved bed mesh.
- Setup checklist: “First print deducted” was ticked although nothing had been deducted from a spool yet.

## 0.19.0

- Print speed: while a print is running, choose Silent, Standard, Sport or Ludicrous right in the app (Anycubic Kobra: three levels; Bambu Lab, Elegoo, Creality, Flashforge and Klipper printers: four).
- Before printing: tick “Vibration compensation” (Anycubic LAN, Bambu Lab) and “Flow calibration” (Anycubic LAN, Bambu Lab, Flashforge AD5X and Creator 5). The app remembers your choice per printer.

## 0.18.2

- Elegoo Centauri Carbon 2: the anonymous print start report now says whether “busy” came from the printer status, the upload or the start command.
- Flashforge Creator 5 / 5 Pro: “Print” only uploaded the file, the printer did not start. The app now uploads first and then starts the print with the head assignment, the way the FlashForge app does.
- Flashforge Creator 5 / 5 Pro: a print only counts as started (and filament is only deducted) once the printer really runs; otherwise you get a clear message.
- “Report a problem”: send errors in the log now include the step and the error message (home network addresses removed).

## 0.18.1

- On a computer: printers on the left; on the right, for each printer, “Controls” with fans, light and the filament box (drying) – open, above “Running low” and “Recently printed”.
- The camera button now sits right under the print, above the slots.

## 0.18.0

- Maintenance: plan recurring tasks for each printer – due after print hours, kilograms of filament, a number of prints or days, whichever comes first. Counted from your real print history; eight templates to start with.
- The printer card shows when maintenance is due or coming up; “Done” starts the count again and keeps a short history with your note.
- With the agent: a notification on your phone when maintenance is due (can be switched off under Settings → Notifications).
- On a computer, each printer card has a column on the right: the camera first, below it fans, light and the filament box – open, without tapping “Controls”.
- Model search on a computer: areas start folded, like the platforms.

## 0.17.0

- Back to the familiar teal look and app icon – with a tidier layout.
- Printers: the heading switches between overview, print jobs, library and adding a printer; Print sits right next to it.
- The setup steps fold into one slim line that names the next step.
- Each slot appears once, as a spool with material and grams – tap a slot without a spool to assign one.
- Fans, light and the filament box (drying) sit behind “Controls”; the camera has its own button.
- On a computer, printers sit side by side with “Running low” and “Recently printed” next to them, and the top menu is shorter (Statistics, Settings and Community under “More”).
- Spools open as a list, with “+ Spool” next to the heading and the filter inside the search field.
- Library: Upload next to the heading, storage below it; on phones, file type, fits-on, tags and sorting sit behind the filter button.
- Model search: “Trending” as a grid instead of a swipe row, one small bookmark button per card, platforms folded on a computer.

## 0.16.0

- New look in the familiar 3DSEARCH colours and font: light grey, white cards, orange buttons.
- Slots sit like spools on a shelf, and the progress bar of a running print takes the colour of the filament that is printing.
- On a computer the menu moves into a sidebar on the left.
- Calmer pages: printer status shown as a word, no extra sentence under every heading, a flat bar at the bottom on phones.
- The Home Assistant side panel keeps its Home Assistant look.

## 0.15.0

- More manufacturer accounts, view only: Anycubic, Creality, Elegoo and Prusa Connect join Bambu Lab under Printers → Add printer → “Through your manufacturer account”. Status, slots (ACE, CFS, CANVAS, MMU) and temperatures, finished prints are booked off your spools.
- No LAN mode needed, so the manufacturer’s app keeps working – including Anycubic’s AI detection. Printing and controlling stay with the manufacturer’s app; to print from AllMyPrinters, connect the printer on your home network.
- Sign-in: Anycubic and Creality with the access key from their website, Elegoo and Prusa Connect with email and password (sent only to the manufacturer, not stored). The agent keeps just the access key on your computer.
- Renewed access keys are saved right away, so a restart never logs you out.
- Passwords are no longer trimmed when signing in.

## 0.14.0

- Bambu Lab through your Bambu account (view only): under Printers → Add printer → “Through your manufacturer account”, sign in with your email and the code Bambu emails you – no password needed. Pick the printers from your account; they show live status, AMS slots and temperatures, and finished prints are booked off your spools.
- No LAN mode or Developer mode needed, and Bambu Handy keeps working. Printing and controlling stay with Bambu Handy / Bambu Studio – for printing from AllMyPrinters, connect the printer on your home network instead.
- The agent talks to Bambu directly from your home – your sign-in only goes to Bambu, the access key stays on your computer and isn’t part of backups.
- Plate editor on the phone: the printer row no longer runs past the screen edge when the plate size is unknown.

## 0.13.1

- When the computer running the agent blocks connections to your home network (firewall, antivirus or VPN), the printer card, the printer search and “Check address” now say so and explain what to change, instead of only “not reachable”.
- On Windows the agent names the program that most likely blocks it (an active VPN, the firewall of your antivirus, or the Windows firewall itself) and whether Windows treats your Wi-Fi as “Public”. “Report a problem” includes this too.

## 0.13.0

- Edit 3MF files on the plate: the project keeps its colors, painting, modifiers and print settings. Move, rotate, copy or remove objects, switch to another plate of the file and choose which slot prints each color.
- Add STL parts from the library or your device to a 3MF plate (Bambu Studio and OrcaSlicer projects).
- “New plate”: start with an empty plate in the library or in the print view and add STL or 3MF files.
- “Save as new file” keeps the edited 3MF in your library; the original stays unchanged.
- Library: filter by file type (STL, 3MF, G-code). On the computer a filter sidebar like in the model search – views, file type, “fits on”, folders and tags; active filters as chips you can remove one by one.
- Every model card shows its file type.
- Plate editor: the filament slots sit in the left column, visible without scrolling.
- Plate editor: the bed size stayed “unknown” after updating the slicer container; it is checked again after an hour.
- “1 part” instead of “1 parts”.

## 0.12.1

- Plate editor: parts now follow the mouse or finger while you drag them (before they only jumped to the new spot on release).

## 0.12.0

- Edit plates: move, rotate, tilt, scale, mirror and copy parts on the print plate, lay a part on any face (tap it or let the app pick the best one).
- Choose the slot per part on multi-color printers and supports per part (off, automatic, from plate only).
- Warns when a part sticks out over the edge or parts overlap, and shows which of your other printers the plate also fits on.
- “Slice & print” prints exactly this layout; saved plates keep it, so “Print” in the library repeats the same arrangement.

## 0.11.0

- Find models like on 3DSEARCH: a filter sidebar on the computer (platforms with checkboxes, sort, price, categories, your library), active filters as chips you can remove one by one.
- Contests: running and past design contests from MakerWorld, Printables, Creality Cloud, NexPrint and MakerOnline with prizes, deadline and the submitted models – bookmark them or add them to a collection.
- Model cards show platform, designer, likes, makes and tags, with “Bookmark” and “Add to collection” right on the card.
- Printers: a clear “Turn on live view” button; on the computer the camera picture is smaller.

## 0.10.0

- New library: views “Recently printed”, “Never printed”, “Multi-color” and “Plates” (sidebar on the computer, dropdown on the phone).
- “Fits on”: pick a printer and the library shows which models fit on its bed.
- “Print again”: your latest prints at the top of the library, one tap opens the model with the printer it was last printed on.
- Quick actions on every card (“Print”, “Onto a plate”); model details show size, last print and whether it fits your printers.

## 0.9.0

- Build plates from your library: select several STL models and tap “Onto one plate”, or add models in the print view with “From the library”. Each model keeps its own count and slot.
- “Save as plate” keeps the combination as a library entry with a picture of its parts and its own print log; “Print” loads everything again.
- Print preview: the whole print bed is visible at the start (surface, 25 mm grid, outline), the model at its real position.
- Print preview: single-color prints in the color of the chosen slot, with a switch back to the line types.

## 0.8.4

- Library on a NAS: if the NAS sends no data for 60 seconds, “Print” stops waiting and says so in the window (before: up to 5 minutes on “Loading file …”). The seconds count up while loading; a file that's gone from the NAS gets its own message.
- Klipper printers that answer the start command late (e.g. Kobra S1 with Rinkhals): the agent checks for about 30 seconds whether the print runs, instead of once after 4 seconds.
- Settings → About shows “AllMyPrinters Agent” with its version, and in the paired Android app the app's version too.

## 0.8.3

- Models: new “Just added” list below “Trending now” – the newest models as a grid, with “Load more”.
- Warns when your own slicer container runs 1.0.4–1.0.7: with those versions Bambu Lab printers don't load filament from the AMS. Update the container to 1.0.8.

## 0.8.2

- Tidier settings: six groups you can open and close; only one is open at a time.

## 0.8.1

- Settings → Monitoring links straight to the setup guide for the detection service and says when it can’t be reached.

## 0.8.0

- New card **Monitoring** in the settings: before every print the agent compares the camera image with a picture of the empty plate and asks first if something still seems to be on it.
- Failure detection (spaghetti) is prepared too, but it needs the Obico detection service as a separate container. Home Assistant OS can't run it inside this app; if you run it elsewhere on your network, enter its address under Settings → Monitoring.

## 0.7.4

- Anycubic printers in LAN mode: new checkbox “Level the bed before printing” in the print view and for G-code files; the choice is remembered per printer.
- The anonymous print-start report now also covers prints with your own slicer and G-code files you print directly. Switch it off under Settings → Slicer.

## 0.7.3

- After a job sliced on the AllMyPrinters server is sent to a printer, the agent reports anonymously whether the printer started or which error came up (printer type, model, firmware, number of colours; no file, address or ID). It helps us find printers that still cause trouble. Nothing is sent with your own slicer; switch it off under Settings → Slicer.
- Anycubic ACE: an emptied slot no longer shows the material and colour of the last spool.

## 0.7.2

- Spools you assign to a slot are also set on the printer (Bambu Lab AMS, Elegoo Centauri Carbon 2). Bambu spools with an RFID tag are left alone; can be switched off in the settings.
- More reliable printing on Flashforge AD5X/Creator 5 (multi-colour), Bambu Lab, Elegoo Centauri Carbon 2 and Creality.

## 0.7.1

- The print view warns when the spool in a slot won’t last for a print (with a 5 g reserve). You can still print.

## 0.7.0

- New card “Plan” in the settings. During the beta every feature is free; later the agent will be part of an AllMyPrinters subscription.

## 0.6.2

- The app's log is in English now.

## 0.6.1

- Camera and model picture for Home Assistant: the integration (0.2.0) shows each printer's camera and the model that is printing, ready for dashboards.

## 0.6.0

- First version as a Home Assistant app: sidebar via ingress, Home Assistant discovers the integration by itself.
- Home Assistant interface for the integration (printers, slots, boxes, spools, pause/resume/stop, light, fan, drying).
- Fixed: warnings "filament box too humid" and "printer not reachable" were never sent.
