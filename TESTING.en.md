# Testing OPCTagLab 0.1.0-preview.12 on Windows x64

[Download and setup](README.md#download)

Use a test server you have permission to access. Workbench reads values and subscribes to changes. Test bench uses simulated data.

## Five-minute check

1. **Start the app.** Workbench should open with an empty table. Try both themes and resize the window. Check that labels are readable at your usual Windows display scale.
2. **Connect.** Enter the server URL and select **Discover**. Check the endpoint and security mode. Before trusting a new certificate, verify its fingerprint with the server administrator through an independent channel.
3. **Read and subscribe.** Expand a folder. With no boxes checked, both commands should be disabled. Check several changing tags, highlight a different row and select **Read once**. Only the checked tags should appear. Their values and timestamps should stay fixed. Select **Subscribe**. Values should now update. Both commands should preserve the check marks, and repeating them should leave each tag listed only once.
4. **Check the selection scope.** Select a collapsed folder and choose **Select all**. Only its tags, including nested structure fields, should be checked. Repeat with one of two sibling structures. Only fields in that structure should be checked. Click an empty area of the tree to clear the row highlight while keeping the check marks. **Select all** should now check only visible tags. During a search, it should check only matching variables.
5. **Remove rows.** Add several tags to a separate table. Click the first row, Shift-click the third, then Ctrl-click one more row. Choose **Remove**. Only those four rows should disappear. **Remove all** should clear this table and leave other tables and tree check marks intact. Return to the original table.
6. **Inspect a signal.** Compare its value, type, units and timestamp with the server. The mini chart starts when you subscribe. A constant value should appear as a horizontal line during an active subscription.
7. **Check trends.** Double-click a row, choose 5 minutes and select another tag below the chart. The chart should switch immediately and keep the same range. Press **Esc**. The selected row and inspector should show the same tag.
8. **Reopen the project.** Save under a new name, disconnect and reopen the file. Keep a copy of older projects because saving upgrades the file format. Reconnect manually and check that subscriptions resume.

## Known limitation

A test with 1,000 tags at a 250 ms interval showed missed intermediate values. A flat chart does not rule out short pulses.

## Reporting an issue

[Open a public issue](https://github.com/AlexandrZorin/OPCTagLab-Releases/issues/new). Include the app and Windows versions, display resolution and scaling, language, theme, server software or PLC model, security mode, tag types and count where permitted. Describe the steps, expected and actual results, and how often the issue occurs.

Only share screenshots and timestamped log excerpts if authorized. Redact addresses, user names and sensitive equipment details. Never share passwords or private keys.
