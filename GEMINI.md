# Social Post Flow

Schedule and publish social media posts to Facebook, X, LinkedIn, Instagram, Threads, Pinterest, TikTok, Bluesky, Mastodon, Telegram, Google Business Profile and VK using the Social Post Flow MCP server.

On first use, Gemini CLI opens a browser so the user can sign in to Social Post Flow and approve access. Social profiles are connected in the web app at https://app.socialpostflow.com/profiles, not through these tools.

## Tools

| Tool | Purpose |
| --- | --- |
| `get-user-tool` | Account, subscription status, timezone and usage stats. |
| `list-profiles-tool` | Connected social profiles, with each profile's `connected` state and `failure_reason`. |
| `list-posts-tool` | The user's posts, filterable by profile and status. |
| `get-post-tool` | A single post by ID. |
| `create-post-tool` | Create a post for one or more profiles. |
| `create-bulk-posts-tool` | Create up to 50 posts in one call. Always check `errors` as well as `data`. |
| `update-post-tool` | Edit a scheduled post. |
| `delete-post-tool` | Delete a scheduled post. |

## Rules

- Call `list-profiles-tool` before creating posts. Use the returned IDs; never guess them. A profile with `connected: false` can't publish until the user reconnects it in the web app.
- Before creating, updating or deleting a post, show the user the profiles, text, media and timing, and get explicit confirmation. Say plainly when `schedule_type` is `immediate`, as it publishes publicly straight away.
- `schedule_type` is one of `immediate`, `queue_start`, `queue_end` or `scheduled`. For `scheduled`, pass `scheduled_at` as a future ISO 8601 datetime with a timezone offset. Interpret times like "tomorrow at 9am" in the user's timezone from `get-user-tool`.
- `media_urls` must be publicly accessible URLs. Local files can't be uploaded.
- Only posts with status `scheduled` can be updated or deleted.
- If a tool returns an error, show the message to the user rather than retrying. It usually names the field or limit at fault.
- Engagement analytics and direct messages aren't supported.

Docs: https://www.socialpostflow.com/documentation/mcp/
