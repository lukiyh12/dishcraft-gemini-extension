# Dishcraft Gemini CLI Extension

Official Gemini CLI extension for [Dishcraft](https://trydishcraft.com) — search community recipes, scale servings, merge shopping lists, and save or publish recipes directly from Gemini CLI.

- **Remote MCP URL:** `https://trydishcraft.com/mcp`
- **Transport:** Streamable HTTP (`MCP 2025-11-25`)
- **Authentication:** OAuth 2.1 with PKCE (`S256`) and RFC 7591 Dynamic Client Registration (DCR)
- **Docs:** https://trydishcraft.com/ai
- **Privacy Policy:** https://trydishcraft.com/privacy
- **Terms of Service:** https://trydishcraft.com/terms
- **Support:** support@trydishcraft.com

## Installation

```bash
gemini extensions install https://github.com/lukiyh12/dishcraft-gemini-extension
```

Restart Gemini CLI if it is running, then authenticate with your Dishcraft account:

```bash
/mcp auth dishcraft
```

Sign in with your Dishcraft account (Google, Apple, or email) on the consent screen and choose any optional permissions you want to grant. You can disconnect anytime in **Dishcraft → Profile → Settings → Connected AI tools**.

## Included Tools (27)

- **Public read (`recipes:read`):** `search_recipes`, `search_by_ingredients`, `get_recipe`, `get_recipes`, `scale_recipe`, `make_shopping_list`, `list_popular_tags`
- **Draft & publish (`recipes:write`):** `create_recipe_draft`, `save_recipe_variation`, `import_recipe_from_link`, `publish_recipe`
- **Optional private read (`recipes:read_private`):** `list_my_recipes`, `get_my_recipe`, `list_my_bookmarks`, `list_my_collections`, `get_my_collection`, `list_my_cook_logs`, `get_my_cooking_context`, `get_active_cook_session`
- **Optional account actions (`account:write`):** `bookmark_recipe`, `follow_cook`, `post_comment`, `log_cook`, `update_my_recipe`, `hide_my_recipe`, `control_active_cook`, `log_cook_tweak`

## Example Prompts

- "Find a quick kimchi fried rice recipe on Dishcraft."
- "Scale this recipe to 6 servings and build a combined shopping list."
- "Save the recipe from our conversation as a private Dishcraft draft."

Operated by LegAI Assistant, Inc.
