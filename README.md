# ProductBridge for Cursor

Connect Cursor to your [ProductBridge](https://productbridge.io) workspace. The agent can search what your customers are asking for, keep the roadmap up to date, and write changelog posts and help-center articles for the work you ship, without you leaving the editor.

This plugin adds ProductBridge's hosted MCP server (`https://mcp.productbridge.io/mcp`) to Cursor. It contains no code and no credentials: you sign in with your ProductBridge account the first time you connect.

## What you need

- A ProductBridge account that is a member of at least one workspace.
- A workspace whose plan includes MCP access. If none of your workspaces qualifies, the sign-in page tells you so and links to billing.

## Install

### From the Cursor marketplace

1. Open **Customize** in Cursor and search for **ProductBridge**.
2. Click **Install** and choose whether to install it for this project or for your user.

### Manually

Add the server to `~/.cursor/mcp.json` (all projects) or to `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "productbridge": {
      "url": "https://mcp.productbridge.io/mcp"
    }
  }
}
```

No API key or header is needed. Cursor handles sign-in.

## Sign in

The first time Cursor connects to ProductBridge, it opens your browser:

1. Sign in to ProductBridge, if you are not signed in already.
2. Pick the workspace Cursor should work in.
3. Click **Approve**.

The browser returns you to Cursor and the ProductBridge tools appear. Cursor keeps you signed in and renews access in the background. If your access expires, Cursor asks you to sign in again.

Each connection works on one workspace, the one you approved. Every tool call reads and writes only that workspace's data.

## Tools

Tools marked **write** change data in your workspace. Content they create or change can appear on your public feedback board, roadmap, changelog or help center. Cursor asks you to approve tool calls unless you have changed that setting. Deletes are soft deletes.

### Feedback

| Tool | Access | What it does |
|---|---|---|
| `get_feedback_list` | read | List feedback posts with optional filters. |
| `search_similar_feedback` | read | Find semantically similar feedback posts using AI vector search. |
| `get_feedback_by_segment` | read | Get feedback posts from users in a specific user segment. |
| `get_feedback_insights` | read | Get the feedback insights overview: volume and trend, sources, most-requested themes, engagement and top contributors. |
| `create_feedback` | write | Create a new feedback post. |
| `update_feedback` | write | Update fields on an existing feedback post. |
| `upvote_feedback` | write | Toggle an upvote on a feedback post. |
| `delete_feedback` | write | Soft-delete a feedback post. |
| `list_feedback_boards` | read | List the feedback boards in your workspace. |
| `list_feedback_statuses` | read | List the statuses available for feedback posts. |
| `list_feedback_categories` | read | List the categories available for feedback posts. |
| `list_feedback_tags` | read | List the tags available for feedback posts. |
| `list_user_segments` | read | List user segments, for use with `get_feedback_by_segment`. |

### Roadmap

| Tool | Access | What it does |
|---|---|---|
| `get_roadmap` | read | List roadmap items with optional filters. |
| `create_roadmap_item` | write | Create a new roadmap item. |
| `update_roadmap_item` | write | Update fields on an existing roadmap item. |
| `delete_roadmap_item` | write | Soft-delete a roadmap item. |
| `list_roadmap_boards` | read | List the roadmap boards in your workspace. |
| `list_roadmap_statuses` | read | List the statuses available for roadmap items. |
| `list_roadmap_categories` | read | List the categories available for roadmap items. |
| `list_roadmap_tags` | read | List the tags available for roadmap items. |

### Changelog

| Tool | Access | What it does |
|---|---|---|
| `get_changelog` | read | List changelog posts with optional filters. |
| `create_changelog` | write | Create a new changelog post. |
| `update_changelog` | write | Update fields on an existing changelog post. |
| `delete_changelog` | write | Soft-delete a changelog post. |
| `list_changelog_status_codes` | read | List the available changelog post status codes. |
| `list_changelog_types` | read | List the available changelog types (new, improvement, fixed). |
| `list_changelog_labels` | read | List the changelog labels in your workspace. |

### Help center

| Tool | Access | What it does |
|---|---|---|
| `list_help_collections` | read | List help-center collections. |
| `create_help_collection` | write | Create a help-center collection, the top level of the help-center structure. |
| `update_help_collection` | write | Update a help-center collection. Only the fields you pass change. |
| `delete_help_collection` | write | Soft-delete a help-center collection. |
| `list_help_categories` | read | List help-center categories, with article counts. |
| `create_help_category` | write | Create a help-center category under a collection. |
| `update_help_category` | write | Update a help-center category. Only the fields you pass change. |
| `delete_help_category` | write | Soft-delete a help-center category and its articles. |
| `list_help_articles` | read | List and browse help-center articles, with filters and keyword search. |
| `search_help_articles` | read | Search help-center articles by keyword in title and content. |
| `get_help_article` | read | Get a help-center article in full, including its HTML content. |
| `create_help_article` | write | Create a help-center article. |
| `update_help_article` | write | Update a help-center article. Only the fields you pass change. |
| `delete_help_article` | write | Soft-delete a help-center article. |

### Support inbox

Read-only. The agent can read support conversations but cannot reply, resolve or reassign them. Needs a plan that includes Support.

| Tool | Access | What it does |
|---|---|---|
| `list_support_conversations` | read | List support conversations with optional filters and cursor paging. |
| `get_support_conversation` | read | Get one support conversation in full: status, priority, contact, assignee and labels. |
| `list_support_messages` | read | List the messages in a support conversation, with internal notes flagged. |

## Try it

- "What are customers asking for about SSO in ProductBridge? Summarize the top requests and their vote counts."
- "Draft a changelog post for the change on this branch and save it as a draft."
- "Move the 'Audit logs' roadmap item to In progress."
- "Update the help-center article on API keys to match the new settings page in this PR."

## Troubleshooting

- **The sign-in page says no workspace is available for MCP.** None of your workspaces is on a plan that includes MCP access. Ask the workspace owner to upgrade, or upgrade your own plan.
- **The sign-in page says you have no workspaces.** Create a workspace in ProductBridge, then connect again.
- **A create or update call fails because a status, category or tag is not found.** Ask the agent to call the matching `list_*` tool first to get valid values.

## Privacy and security

- Sign-in uses OAuth 2.1 with PKCE. Cursor never sees your ProductBridge password, and no API key is stored in this plugin or in your config.
- Cursor sends ProductBridge the inputs of each tool call, and ProductBridge returns data from the workspace you approved.
- [Privacy policy](https://productbridge.io/legal/privacy-policy)
- [Terms and conditions](https://productbridge.io/legal/terms-and-conditions)

## Support

- Documentation: [ProductBridge MCP server](https://docs.productbridge.io/integrations/ai-assistants/mcp-server)
- Email: [help@productbridge.io](mailto:help@productbridge.io)

## License

[MIT](LICENSE)
