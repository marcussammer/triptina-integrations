# Connection and resumption

Use this reference only for access setup, permission failure, resumption or direct REST. Keep the original trip request while resolving access. REST operation paths below are relative to the verified API base; website paths such as `/agents` are relative to the site origin.

## Guidance freshness is separate from access

Read the public `/api/foundations/guidance` record on the supplied site, or MCP `operationHelp({"operation":"guidance"})`, at start/resumption and after relevant unexpected tool/schema/instruction failures. Compare component revisions with what you last read, fetch changed guidance, and only then retain those revisions as read. A missing check leaves freshness unknown. A content revision or a new package version is not evidence that a valid grant expired; do not open another approval, replace credentials or replay a confirmed write for that reason. Native MCP uses the host's OAuth/refresh handling, not the direct API token-storage procedure below. Static installed packages require the host-supported update process and cannot be silently replaced by a server notice.

If feedback cannot be submitted or confirmed, say you could not confirm submission and retain any existing receipt and offer a concise non-sensitive summary for the person to email to **contact@triptina.com**. A lost response does not prove nothing was saved. Do not email automatically or attach credentials/private sources.

## Reuse first

Check installed MCP tools and their account response before opening another connection. Reuse a valid connection and its actual granted capabilities. A tool visible in another conversation is not necessarily available here. If the host exposes only reads, explain that concrete limit; check for a permitted authenticated HTTP route before requiring a different host. The current starting guide is `https://triptina.com/agent-guide`; use the equivalent page on an explicitly supplied site. Do not switch a test or local task to production.

If MCP needs authentication, use the host's supported OAuth prompt. The person signs in and approves on Triptina. Do not request passwords, email login codes, human cookies or fabricated identity headers. Read `getAccount` again after approval or a permission change.

## Direct REST remains a supported route

Check that the environment can actually send authenticated requests with the required methods and bodies. Reading a public guide proves neither write access nor token storage. Before creating an approval request, read the site's canonical instructions and authorization operation contracts. Follow their device flow, returned polling interval, terminal errors and expiry; do not reproduce the protocol from memory. Present the real returned connection link and connection code as directed. The person completes website sign-in/consent; the assistant makes the API calls.

For ordinary trip authoring, request the server's standard private-editing actions by omitting `scope` in the current direct device request. These currently include `read edit upload delete restore create_trip feedback collections`. Do not voluntarily remove uploads, deletion or restoration just to call the connection “safe”; the person can choose narrower access, and actual mutations still stay within their task. An explicitly read-only or narrower request takes precedence. Publishing stays off and is not gained by those actions. Existing credentials do not acquire missing actions automatically.

Check `/account` after collection: the delegated identity, allowed actions, trip scope, expiry and separate publishing flag. A grant does not give access to source accounts. Keep bearer credentials in supported private connection storage and send them only to the verified API origin without forwarding them on redirects. Never include secrets in chat, logs, source records, project instructions, shared folders or repository files.

## Resume without duplicate grants

Prefer the host's supported credential lifecycle. If only temporary storage exists, explain before approval and offer the supported private persistent storage option from the current guide, with the person's authorization, or temporary access with occasional reconnection. Do not claim a temporary file survives a fresh conversation.

On resumption, check the supported credential store or the specific private location already authorized. An unexpired grant on the website is permission, not a retrievable token; its ID or extended expiry cannot restore a lost secret. If it is lost, follow the current replacement flow: a new approval link, then **Change access (optional) → New or replacement connection → Replace** for the existing assistant. Explain the replacement rather than silently leaving another active connection. Agents cannot administer their grants. Deleting a local token does not revoke the website grant; the person controls revocation on `/agents`.

After access is verified, find/read the existing trip and continue from the last confirmed state. If setup is declined or a required capability is unavailable, retain a concise description of the pending task and state exactly what has and has not been saved. Do not promise an installation will fix an unverified host restriction.
