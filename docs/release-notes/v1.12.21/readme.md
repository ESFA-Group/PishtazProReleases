# What's New in 1.12.21

This release brings together the features and fixes added since 1.12.13. It adds the user manual inside the app, a redesigned Logic Editor, relay locking in the System Configurator, and STUB protection for distance relays. Availability of protection settings and signals depends on the relay model and firmware.

> Screenshots are from PISHTAZ Pro 1.12.21. Fault records use demo data. Click any image to open it at full size.

<!-- Reviewed source range: Pishtaz211 bca7044c1..f5045fd03 (version 1.12.21). -->

---

## 📖 User Manual Inside the App

[![User Manual pane beside the Auto Reclose settings](../../images/release-notes/v1.12.21/manual.jpg)](../../images/release-notes/v1.12.21/manual.jpg)

*The manual follows the selected page, so you can read the Auto Reclose section alongside its settings.*

- The user manual now opens in a pane beside the page you are working on. Open it with **F1**, the **?** button on the status bar, **Help > User Manual**, or a page's **Test Guide** button.
- The pane follows you: when you select another page, it moves to that page's section of the manual. Pages the manual does not cover say so, instead of showing the previous page's section.
- The manual is shown as text, with its tables and figures, in the Vazirmatn font. Use **Contents** to search for a section, the arrows to move between sections, and the zoom buttons to change the text size. **Print** prints the current section, and **Open PDF** opens the full manual at the same place.
- Answers to frequently asked questions are shown under the protection functions, wiring, I/O, recorder, and communication sections they belong to.
- The Auto Reclose page has a step-by-step **Test Guide**, which can also be printed.
- A page's **?** button still opens the PDF manual, as before. If the pane is open, it moves to the same section.
- **Guided Tour** has moved from the Tools menu to the new **Help** menu. In the System Configurator, the help button is now on the status bar.

----------------------

## 🧩 Redesigned Logic Editor

[![Logic Editor with the Blocks library, diagram, minimap and Properties panel](../../images/release-notes/v1.12.21/logic.jpg)](../../images/release-notes/v1.12.21/logic.jpg)

*Use the minimap to move around a diagram. The orange frame marks the area currently in view.*

- The Logic Editor has a new layout: the **Blocks** library on the left, the canvas in the middle with **Problems** and **Simulation** tabs below it, and the **Properties** panel on the right.
- **Blocks** lists every block, grouped, with its symbol and a short description. Search it (for example "delay", "and", or ">"), then click a block to add it at the centre of the canvas, or drag it to where you want it.
- **Properties** shows the selected block's description, its settings, its live value while simulating, and **Duplicate** and **Delete** buttons. With nothing selected, it shows the diagram's block and connection counts, memory usage, problems, and the keyboard shortcuts.
- A minimap in the corner of the canvas shows the whole diagram, with the visible area framed in orange. Click or drag in it to move the view.
- **Debug Mode** is now the **Edit / Simulate** switch on the toolbar. Simulation works as before: set the inputs in the **Simulation** tab and watch every block on the canvas. The diagram stays locked while simulating.
- **Validate** lists the problems it finds in the **Problems** tab. **New** and **Open** now use **Ctrl+Shift+N** and **Ctrl+Shift+O**.
- Analog gates with an on/off result (comparators, setpoints, live zero, deadzone hysteresis, Float to Bool, INT32 multiply) can now drive digital gates and Bool to Float. This works in the editor, in saved diagrams, and in simulation.
- **Fixed:** the second boolean input of the analog logic was written to the wrong setting address. It now matches the relay firmware.

----------------------

## 🔌 More Logic Inputs

- Distance relays can now use their distance functions as logic inputs: distance zones, pilot zone, faulty loops, power swing, load encroachment, dead line, tele-protection send, trip, and carrier reception, and transmission line thermal overload. They are in the new **Distance Protection** and **Transmission Line Thermal Overload** groups and the **Tele-Protection** group, named like their matrix rows.
- The switch-on-to-fault **Start** and **Trip** signals are now logic inputs, for both the general SOTF function and distance SOTF.
- The output matrix's **Logic** column now shows where these signals are used in the logic.
- Logic inputs are now offered only on firmware that provides them. Before, 231 items were listed on every firmware, and on older relays they always read 0.

----------------------

## 🔒 Relay Locking in the System Configurator

[![Locked By column on the Devices page in System Configurator](../../images/release-notes/v1.12.21/locking.jpg)](../../images/release-notes/v1.12.21/locking.jpg)

*The Locked By column appears between Firmware and Message on the Devices page.*

- The System Configurator now locks a relay while an engineer works on it, so only one engineer at a time can change it. Everyone can still read it. This needs communication-module firmware that supports the session lock.
- Reading a relay takes its lock when it is free. If someone else holds it, the read still happens, and a write is stopped with their name, address, and how long they have held the lock.
- The new **Locked By** column on the Devices page shows **You**, the engineer who holds the lock, or **Not supported** for firmware without a session lock. Right-click a relay for **Release Lock**, or **Take Over…** to take the lock from someone else after confirming.
- A lock is released when you close the app, or after 30 minutes in which the relay was not read, written, or edited. If someone takes over your lock, you are told who.
- Before writing, the System Configurator now checks whether the relay changed since you read it. If it did, you are asked before it is overwritten. This check works on every firmware.
- Reading and writing no longer wait forever for a relay that has stopped answering.

----------------------

## 🛡️ STUB Protection for Distance Relays

[![STUB Protection settings for a PSD83 distance relay](../../images/release-notes/v1.12.21/stub.jpg)](../../images/release-notes/v1.12.21/stub.jpg)

*Expand Phase Stage to see the pickup current and delay for each protection group.*

- A new **Distance > STUB Protection** page (50STUB) sets end-fault protection: function status, release source (CB auxiliary contact or line isolator input), the isolator-open and block inputs, and the phase and earth stages with their pickup and delay. It is available from relay firmware 1.4.0.
- New setting files start with the function off and with 1.5 pu / 1500 ms for the phase stage and 0.3 pu / 1500 ms for the earth stage.
- STUB **Start** and **Trip** signals for Phase A, B, C, and Earth are added to the relay output, LED, fault recorder trigger, and blocking matrices, to the fault-record signals, and to the logic inputs.

----------------------

## 📈 Distance Settings

- The **Angle of K0** range for Zone 1 and the upper zones is now −180° to 180° (it was −30° to 30°).
- New setting files use 70° for the **Quad Left Line Angle**, as in the relay firmware.
- Power swing blocking's **Remaining Time** has moved to the **Conventional** section, and is enabled only when the blocking type is Conventional, because only that method uses it.

----------------------

## 🧾 Fault Records

[![Disturbance Recorder with Show Detail Lines selected](../../images/release-notes/v1.12.21/faults.jpg)](../../images/release-notes/v1.12.21/faults.jpg)

*Show Detail Lines displays the additional LCD text beneath each fault in the list.*

- The Disturbance Recorder list and Fault Logs now show the second and third lines of each record, as the relay shows them on its LCD, with details such as magnitudes and trip and CB times. **Show Detail Lines** hides them. They are included in searches while shown, and printed in the PDF report. Records from older firmware look the same as before.
- Active Group, Fault Duration, and CB Operation Time are now shown in the title of the **Fault** panel, instead of in the measurements table.
- Selecting a row in the Disturbance Recorder, Fault Log, Events, or Security Events list no longer shows the read-only warning.

----------------------

## 📊 COMTRADE Viewer

- **Open**, **Export**, and **Copy** are now on the left of the toolbar, beside the title.
- A new **Problems** panel lists what a view could not draw and any errors, instead of showing message boxes. A status bar chip shows the counts. Records with no channels, no sampling rate, or invalid or missing samples are reported there.
- In the **R-X** view, notes about missing impedance and the cursor read-outs have moved from the diagrams to the Problems panel.

----------------------

## 🪪 Registration

- On first start, PISHTAZ Pro asks for your name and mobile number so we can let you know about new versions. The mobile number is now checked before it is saved. Before, the installer asked for these and could not check them, so a mistyped number was never noticed.
- Details already given to an older installer are kept, so you are not asked again.

----------------------

## 🔧 Other Improvements and Fixes

- System Configurator: the Subnet page's Subnetworks toolbar is tidier and its issue icons now show. **Duplicate** now works for GOOSE publishers. In the Data Model, cancelling a disable during a search now shows the item ticked again.
- Matrix rows for functions that no relay model offers are no longer shown.
- **Fixed:** writing to the relay from another page before opening the **Bay** page could replace the relay's bay diagram with an empty one.
- **Fixed:** the Home page kept showing **Connected** after the cable was unplugged.
- **Fixed:** saving a relay file could fail on firmware 1.1.15 and older.
- **Fixed:** report export failed when the Logic page had never been opened, and tall diagrams could break the PDF layout.
