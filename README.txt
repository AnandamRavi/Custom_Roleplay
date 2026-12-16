# Custom Roleplay — Scenario Editor v2

This is an update to the standalone Custom Roleplay scenario creator. It does not modify the original Articulation Role-play app.

## What's new
- Editable fields for the whole scenario.
- Separate sections for known facts, Gemini assumptions and unknowns.
- Individual lock/unlock controls and Lock all / Unlock all.
- Gemini refinement works only on unlocked fields. The server restores locked values exactly after the AI response.
- Generate another version creates a separate alternative; it does not overwrite the current editor version unless you explicitly choose **Use this alternative**.
- Confirm scenario records the final edited version in the current browser session. The spoken role-play is a later development stage and is not included yet.

## Before updating
1. Open your **Custom Roleplay** Apps Script project.
2. Make a backup copy of the project first: in Apps Script, use the project menu / Overview to make a copy if available, or use File > Make a copy from Drive. Name it `Custom Roleplay - backup before editor v2`.
3. Do not change the original Articulation Role-play project.
4. Do not change or re-enter your Script Properties. Existing API keys remain stored there.

## Install
1. In the Custom Roleplay project, open `Code.gs`.
2. Select all its contents and replace them with the complete contents of the new `Code.gs`.
3. Open `Index.html` and replace all its contents with the complete contents of the new `Index.html`.
4. Save both files.
5. Do not deploy until both files are saved and there are no red syntax-error indicators.
6. Choose Deploy > Manage deployments. Click the pencil/edit icon for the existing Custom Roleplay web app deployment.
7. For Version, choose **New version**. Keep the existing Execute as and Who has access settings unchanged.
8. Click Deploy and open the existing web app URL.

## Test sequence
1. Generate a scenario from the same database-performance example you used before.
2. Edit one section manually.
3. Lock that section.
4. Ask Gemini to refine something else. Check that your locked edit remains exactly unchanged.
5. Unlock the section and refine again.
6. Click Generate another version. Check that your current version remains intact until you choose whether to use the alternative.
7. Confirm the scenario.

## API properties
The existing Script Properties are reused. Do not share API keys in chat or put them into either file.
