Steam content is natively supported via `type = "steam"`.

## Setup

1. Install [Canonical's Steam snap](https://snapcraft.io/steam)
2. Sign in to Steam with a [managed child account](https://help.steampowered.com/en/faqs/view/054C-3167-DD7F-49D4)
3. Disable Steam Overlay (Steam --> Settings --> In Game --> Enable the Steam Overlay while in-game)
4. Install content from Steam library -- either from the child's library or in the Steam Family library
5. Launch all content you intend to configure below once
6. Permanently dismiss the controller warning if it appears

## Configuration

To configure a Steam entry, just use `type = "steam"` and provide the `app_id`.

The `app_id` can be retrieved from Steam by right clicking on the game in your library --> Properties --> Updates --> App ID.

```toml
[[entries]]
id = "steam-a-short-hike"
label = "A Short Hike"
icon = "~/Games/Icons/A_Short_Hike.png"

[entries.kind]
type = "steam"
app_id = 1055540

# Set availability rules via [entries.availability] and time limits with [entries.limits] here
```

## Child-friendly content examples (not sponsored)

### Putt Putt series

### A Short Hike

### Celeste