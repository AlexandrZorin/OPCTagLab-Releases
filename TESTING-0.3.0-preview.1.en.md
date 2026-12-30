# Testing OPCTagLab 0.3.0-preview.1 on Windows x64

Extract the entire ZIP into its own folder and run OPCTagLab.exe. The .NET runtime is included. Only connect to servers you have permission to test.

Version 0.3 is under development. The primary build for user testing remains 0.2.0-preview.9. Extract 0.3 separately and use copies of projects.

## Help checks for 0.3.0-preview.1

1. Offline, click ? and enter "subscription". Open the watch article. Enter "zzzzzz0000", check the no results message and click Clear.
2. Open Waves.otlab and select Pressure on Test bench. Change amplitude on Simulation without applying it. Press F1 and check the generator article, illustration and draft. Repeat in the separate settings window.
3. Open From table and press F1. Verify the import article and illustration. Click ? to return to Quick start. Repeat in Russian with "подписка" and switch themes.

## Test bench settings since 0.2.0-preview.9

1. Open Waves.otlab with the server stopped. Select Pressure on Test bench. Set amplitude to 3 and offset to 5 on Simulation. Check the range from 2 to 8. Click Apply.
2. Select multiple rows. Right-click Valve, choose Tag settings, check the name and press Esc. Check that the selection and previous draft are intact. Hide Properties and right-click Valve to open Simulation settings.
3. For Boolean Square set period to 4 seconds, phase to 0 and duty cycle to 25%. Amplitude should be hidden. Click Apply. Double-click Valve and select 10 seconds. Start only the server. Check the chart hint and read-only generator settings.
4. Click Start simulation. Expect 1 second True and 3 seconds False. Check both global and individual pause hints. Repeat in a narrow window and in the other language.

## Help and panels since 0.2.0-preview.8

1. Without internet access, press F1 in Workbench. Keep help open alongside the app and follow Quick start using Pump01.otlab. Click ? on Test bench. Only one help window should be open. In Import tags, find the explanation for DateTime and follow the link to Generators.
2. Change the language and theme. Check the current article, tables and links. Navigate the tree with the arrow keys and scroll with Page Up and Page Down. Press Esc in help. Subscriptions and simulation should continue.
3. With a subscription running, check a tag and select a row. Drag both side dividers and the horizontal divider above Recent events. Hide all three areas using Panels. On a wide window also try the three toolbar buttons. The table should fill the space without losing check marks or selection.
4. Choose Panels, then Columns and hide Trend. Create a second table, save a copy of the project and restart. Check panel and column visibility. Open the copy and check the active table. Restore the panels, verify sizes and choose Reset layout. Test bench should keep its own layout.
5. Repeat at 1366x768 and 100%, then at 1920x1080 and 150%. In a narrow window switch side panels from the menu. Check that the table remains usable when resizing.

## Browsing and projects in preview.7

1. Allow a session on a test server but temporarily deny Browse on Objects. Check the log for a successful connection and a separate Browse error code. Restore access and click "Retry loading tree". The tree should load in the same session.
2. Save a copy to a slow drive while watching a subscription. Values should keep updating. Edit the project while the write is in progress. The unsaved changes indicator should remain visible. Save again.
3. Test canceling both open and save with a disposable copy. Editing is disabled while opening a file. The progress indicator and Cancel button remain available. Canceling before replacement or a write failure should preserve the original file and current edits. If you try to close the window during file operations, close it again once they finish.

## Waveforms in preview.6

1. Open Waves.otlab in Workbench. Select Pressure on Test bench with the server stopped. Set the bounds to 2 and 8 bar. Check amplitude 3, offset 5, period 30 s and phase 0. Expect 5, 8, 5, 2 and 5 bar at 7.5 s intervals.
2. Set frequency to 0.1 Hz and phase to 90 degrees. The period should be 10 s and the first sample 8 bar. Choose Cancel to restore the applied settings.
3. Check Level (triangle), Speed (sawtooth), Valve (25% duty cycle), Temperature (random values every 500 ms) and PressureNoise (sine with noise up to 0.1 bar in either direction).
4. Start the server and generators. Connect from Workbench. All six tags should be read-only. Reset repeats the calculated sequence for the same tag address and Seed.
5. Save a copy and reopen it. The parameters should persist with the server and generators stopped.

Projects using new generators require file format 4. Keep a copy for older builds. The calculation step is in ms. The server updates every 100 ms and the bench table every 500 ms. Short pulses can be missed. The preview covers two periods or 32 random steps. Long previews use 1024 intervals plus the rising and falling edges of Square pulses captured by the calculation step.

## Run the sample

1. Open Pump01.otlab in Workbench before starting the server. In Test bench choose Start server. The default endpoint is `opc.tcp://127.0.0.1:4841/OPCTagLab`. Local processes can read the test data anonymously without encryption.
2. Return to Workbench, choose Discover, then Connect. If port 4841 is busy, choose a free port on the stopped bench and create a matching client profile.
3. Check the session list. Click Start simulation and set FaultCode to 17 with Apply. Running should toggle every two seconds and Speed should ramp from 0 to 1500 rpm over ten seconds. Try pause, resume and reset.
4. Set FaultCode to 17 again and restart the server. Check that the manual field and an independent OPC UA client both show 17. Reset should restore 0. The sample tags are read-only by default.

## Test external writes

1. Stop the server and select FaultCode in Manual mode. Enable Allow writes (ReadWrite), set limits 0 and 100 and initial value 0. Choose Apply. Check the Manual RW marker and save a copy.
2. Start the server. Any local OPC UA client can modify RW tags anonymously without encryption. Use test data only. Workbench is read-only. Use another client on this PC to write.
3. Write UInt16 value 17 to ns=2;s=Pump01.FaultCode. Verify the table, editor, trend and subscription. Try 0 and 100, then restore 17. UInt16 value 101 should return BadOutOfRange. Int32 value 17 should return BadTypeMismatch. Neither should change the stored value.
4. Open Write log. Check time, result, session, address and type. Filter by BadOutOfRange, copy and clear. The log keeps up to 500 results in memory and omits tag values.
5. Confirm that Running and Speed reject writes even while paused. Stop the server, disconnect and reopen the project. Verify permissions, limits, initial value 0 and an empty log. Disable writes and apply, then start the server and verify that writes fail.

## Edit, import and save

1. Stop the server. Create an Inputs folder and add Pressure with string ID Inputs.Pressure, Float, Ramp, limits 0 and 10 and a five-second period. Apply the changes. Double-click the row to try the 10, 30 and 60 second charts. Try an Int16 ramp from 0 to 1 and check both levels.
2. In Workbench select the source table. In Test bench choose a destination folder and select From table. For a copy without an extra path prefix, select the root. Only healthy snapshots are preselected. A type mismatch must block the previous reading. Disconnect after opening the preview and verify that importing a stale snapshot fails. Reopen offline and select tags explicitly.
3. Try Keep source NodeIds and URIs and Keep folders. Compare each path and address. The bench supports numeric, string, GUID and opaque IDs at namespace indices 2 through 64. Use local IDs for reserved indices, missing URIs or conflicting assignments. Try to reuse Pump01 index 2 with another URI. Check that the conflict blocks import. For an exact copy at index 2, use a separate project and remove the example tags first. Copy a full NodeId in the inspector and verify it after reopening. Disconnect and reconnect before applying a snapshot. The old snapshot should be blocked. Older projects and manually entered tags may lack browse paths.
4. Try Select all, Clear all and Use default values. Give two checked rows the same identifier in one namespace. Both should show a conflict before import. Edit one ID or choose Skip conflicts. Cancel and verify that the bench is unchanged. Repeat and import the desired rows. Verify them with another local client.
5. Apply edits and save the project. Disconnect, stop the server and reopen the file. Check the port, empty folders, tag addresses, units, initial values and generator settings. Nothing should start automatically. Runtime overrides do not replace configured initial values. Imported snapshots may contain sensitive process data. Keep a copy of older files before saving in the new format.

## Workbench checks

1. **Start the app.** Workbench should open with an empty table. Try both themes and resize the window. Check that labels are readable at your usual Windows display scale.
2. **Connect.** Enter the server URL and select **Discover**. Check the endpoint and security mode. Before trusting a new certificate, verify its fingerprint with the server administrator through an independent channel.
3. **Read and subscribe.** Expand a folder. With no boxes checked, both commands should be disabled. Check several changing tags, highlight a different row and select **Read once**. Only the checked tags should appear. Their values and timestamps should stay fixed. Select **Subscribe**. Values should now update. Both commands should preserve the check marks, and repeating them should leave each tag listed only once.
4. **Check the selection scope.** Select a collapsed folder and choose **Select all**. Only its tags, including nested structure fields, should be checked. Repeat with one of two sibling structures. Only fields in that structure should be checked. Click an empty area of the tree to clear the row highlight while keeping the check marks. **Select all** should now check only visible tags. During a search, it should check only matching variables.
5. **Remove rows.** Add several tags to a separate table. Click the first row, Shift-click the third, then Ctrl-click one more row. Choose **Remove**. Only those four rows should disappear. **Remove all** should clear this table and leave other tables and tree check marks intact. Return to the original table.
6. **Inspect a signal.** Compare its value, type, units and timestamp with the server. The mini chart starts when you subscribe. A constant value should appear as a horizontal line during an active subscription.
7. **Check trends.** Double-click a row, choose 5 minutes and select another tag below the chart. The chart should switch immediately and keep the same range. Press **Esc**. The selected row and inspector should show the same tag.
8. **Reopen the project.** Save under a new name, disconnect and reopen the file. Keep a copy of older projects because saving upgrades the file format. Reconnect manually and check that subscriptions resume.

## Check the fixes in preview.5

1. On the test bench, start editing a tag and enter a search that returns no matches. Clear the search and check that the draft is intact. Repeat with a new tag.
2. With the local server running, open a Manual tag in detail, change its value and apply it. Switch between 10, 30 and 60 seconds. Check that the transition leaves each chart after the selected interval.
3. In Workbench, enter a known folder NodeId before browsing its parent and check it. Expand the parent. The folder should disappear from the checked count. Repeat for a variable and verify its name in the table.
4. During a long folder selection, uncheck a visible tag. The pending selection should stop without rechecking it.
5. Subscribe to more than 32 test tags, then choose Read once and save the project while reads are pending. Reopen and reconnect. All checked tags should stay in one-shot mode.

## Known limitation

A test with 1,000 tags at a 250 ms interval showed missed intermediate values. A flat chart does not rule out short pulses.

## Reporting an issue

Report problems to the project maintainer. Include the app and Windows versions, display resolution and scaling, language, theme, server software or PLC model, security mode, tag types and count where permitted. Describe the steps, expected and actual results, and how often the issue occurs.

Only share screenshots and timestamped log excerpts if authorized. Redact addresses, user names and sensitive equipment details. Never share passwords or private keys.
