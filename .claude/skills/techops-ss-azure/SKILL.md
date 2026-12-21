---
name: techops-ss-azure
description: Take Azure portal screenshots of one or more resource groups for the Tech Ops team (proof of provisioned resources), in the built-in browser, with tenant and username visible, Essentials open, Group by Type, left menu collapsed. Use when the user types /techops-ss-azure, e.g. "/techops-ss-azure tenant = contoso resource group = rg-contoso-app-dev-01".
argument-hint: tenant = <tenant key> resource group = <rg-name>[, <rg-name> ...]
---

# /techops-ss-azure: resource group screenshots for Tech Ops

Arguments come free-form, for example:
`tenant = contoso resource group = rg-contoso-app-dev-01`
`tenant=fabrikam rg=rg-fabrikam-web-dev-01, rg-fabrikam-web-stg-01`

Read the tenant key and one or more resource group names. If either is missing, ask once.

## Tenants

| Key | Tenant domain (portal `#@<domain>`) | Tenant name in the portal header |
|---|---|---|
| (none yet) | | |

Each person signs in with their own account for that tenant.

**Always ask the user for the tenant domain at the start of every run, before opening the portal, even when the table has one.** Show the table's value as the suggestion, e.g. "Tenant domain for contoso? Last used: contoso.com". Use exactly what the user answers. If it's new or different, update the table row so the next suggestion is current. Never open the portal with a domain the user didn't confirm in this run.

## Rules

- Use the built-in browser (`mcp__Claude_Browser__*`). Load the `anthropic-skills:built-in-browser` skill first if it isn't loaded.
- **Never type a username, password or MFA code.** The user signs in. If the portal shows a sign-in page, or the wrong account or tenant at the top right, ask the user to sign in in the browser pane (show the pane first if `tabs_context` says it's hidden) and wait for "done".
- Only look. Never click Create, Delete, Move, or change tags or settings.
- Don't sign out at the end. The user signs out themselves when Tech Ops confirms.
- Keep the viewport at the desktop size, and take every screenshot at **full scale** (1280x721). Smaller scales save small, unreadable files. Don't use CSS zoom or a tall viewport: both broke the portal layout before.

## Steps, for each resource group

1. **Open the resource group.** Go to `https://portal.azure.com/#@<domain>/resource/subscriptions/<subId>/resourceGroups/<rg>/overview`.
   - If you don't know the subscription ID, open `https://portal.azure.com/#@<domain>/browse/resourcegroups`, filter by the RG name, and click it.
   - Wait about 3 s for it to load.
2. **Check the header.** The top right must show the user's own account and the tenant name in brackets, e.g. `<user>@contoso.com / Contoso (CONTOSO.COM)`. Ask the user once which account to expect if you aren't sure. If it doesn't, stop and ask the user to sign in or switch directory.
3. **Set the view, the same in every shot:**
   - Collapse the left menu: the `«` / `»` toggle near the top left, under Home. Only the `»` should stay visible.
   - Expand **Essentials** so Subscription, Subscription ID, Location, Deployments and Tags show.
   - Set **Group by Type**: click the "Group by none" / grouping dropdown at the right of the resources toolbar, choose **Type**. The grid then shows bold type headers (App Service, App Service plan, ...).
   - **Hide private endpoints and network interfaces.** Tech Ops doesn't need them. Click the **Type equals all** filter pill above the grid (or **Add filter** → Type), untick **Private endpoint** and **Network interface**, and apply. Note "Showing N of N" before and after, so you can report how many were hidden. If the RG has neither type, skip this.
   - Take a screenshot (scale 0.6 is fine just for this check) to confirm all four before starting: menu collapsed, Essentials open, Group by Type, and the Type filter without those two types.
4. **Capture.** Scroll the grid to the top: scroll up at (650, 540), 10 ticks. Then loop:
   - Take a **full-scale** screenshot.
   - Scroll down **2 ticks** at (650, 540), which moves about 4 rows and leaves an overlap, then wait 1 s.
   - Batch about 7 shots per `browser_batch` call.
   - Check that each shot overlaps the previous one: its first row must appear in the previous shot. If a row was skipped, scroll back 1 tick and retake.
   - Stop when the last type group is fully visible and scrolling no longer moves the grid. "Showing N of N" at the bottom gives the total.
5. **Save.** Each screenshot result names its file as `[Image: source: <path>.jpg]` under the session's `tool-results` folder. Copy the files, in order, to:
   `<Downloads>\<TENANT>-Screenshots\<rg>\<rg>-NN.jpg`, where `<Downloads>` is the user's own Downloads folder (`$USERPROFILE/Downloads` on Windows, `~/Downloads` on macOS)
   - Use the tenant key in capitals (e.g. CONTOSO) and two-digit numbering (01, 02, ...).
   - Copy with Bash `cp`, using the random suffix of each blob name (e.g. `cp "$T"/mcp-Claude_Browser-blob-*-<suffix>.jpg "$D/<rg>-01.jpg"`).
   - Count the files after copying.

## Finish

Tell the user:
- The folder path.
- The file count for each resource group.
- The resource count from "Showing N of N", and how many private endpoints and network interfaces were left out.
- Anything that couldn't be captured, e.g. a resource group the account can't see, which needs Reader access or screenshots from the tenant's own team.

Then call `mcp__ccd_turn__wrap_up`.
