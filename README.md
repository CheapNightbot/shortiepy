# shortiepy 🌸

> [!IMPORTANT]
> I personally removed shortiepy from PyPI because I don't think it's worth being on PyPI. Install it directly from GitHub with `pipx` or `uv` instead.

Your local URL shortener (˶˘ ³˘)♡

- 🔒 100% offline - no data leaves your machine
- 🌈 Cross-platform (Linux/macOS/Windows)
- 📋 Auto-copies short URLs to clipboard
- 🎀 Pastel colors & kaomojis everywhere!

<img width="1080" height="720" alt="image" src="https://github.com/user-attachments/assets/44bdedba-410b-49fb-afb1-a13eaa1f3a7a" />

## Installation

- **Using [`pipx`](https://pipx.pypa.io/)**

```bash
pipx install git+https://github.com/CheapNightbot/shortiepy.git
```

- **Using [`uv`](https://docs.astral.sh/uv/)**:

```bash
uv tool install git+https://github.com/CheapNightbot/shortiepy.git
```

To install a specific release, download its wheel from the [GitHub Releases](https://github.com/CheapNightbot/shortiepy/releases) page, then install the downloaded file (replace the version with the one you downloaded):

```bash
uv tool install ./shortiepy-1.2.3-py3-none-any.whl
```

### Run the server automatically on startup - Linux only [Optional]

You can create a systemd (user) service for automatically running the server when you turn on your PC. 

- Check the `shortiepy.service` file at the root of this repository. 
  - Download it and move it to `~/.config/systemd/user/` directory.
- Run the following commands to enable and run the service:
  - ```bash
    systemctl --user daemon-reload
    ```
  - ```bash
    systemctl --user enable --now shortiepy.service
    ```
- To check the status of the service, you can run following command:
  - ```bash
    systemctl --user status shortiepy.service
    ```
  - If you see following output at the end, then everything went well:
    ```bash
    ... systemd[1282]: Started shortiepy.service - shortiepy URL Shortener.
    ... shortiepy[85824]: ℹ  Running shortiepy server on http://localhost:9876
    ... shortiepy[85824]: ⚠  Press CTRL + C to stop the server. (๑•̀ㅂ•́)و✧
    ```

- If for some reason you want to undo above steps (disable auto-start and systemd service), you can run following commands to do so:
  - ```bash
    systemctl --user stop shortiepy.service
    ```
  - ```bash
    systemctl --user disable shortiepy.service
    ```
  - ```bash
    systemctl --user daemon-reload
    ```
  - Then running `systemctl --user status shortiepy.service` should show output saying "No service 'shortiepy.service' found" (or something like that).
  - Additionally, delete the `shortiepy.service` file from `~/.config/systemd/user/` directory.

## Usage

- **Add a URL**

```bash
shortiepy add https://example.com
```

- **Start server**

```bash
shortiepy serve  # will run in forground
# OR
shortiepy start  # will run in background
```

- **View docs**

```bash
shortiepy docs
```

### Create Links from browser

shortiepy supports creating short URLs from within your browser (without having to use CLI `add` command).

You can visit `/new` route and provide `code` (this will be used to generate short url) and `url` (the URL you want to create short link for) query paramters:

- `http://localhost:9876/new?code=meow&url=https://example.com`

    - It will create short link for `https://example.com` using provided short code: `http://localhost:9876/meow`

    - The `code` parameter is optional and can be omitted.

However, vising that URL and route manully is tedious! But if your browser allows it, like I have [Brave](https://brave.com/) browser, you can add a shortcut for it:

- In your browser go to settings and find "search engines". In Brave, it's `brave://settings/searchEngines` and add the following in "Site search":

  - Name: `shortiepy` (or anything you like)
  - Shortcut: `:sh` (or anything you like)
  - URL: `http://localhost:9876/new?url=%s`

<details>
  <summary>Click to See Screen Recording of above steps!</summary>
  
![Add Shortcut in Browser](https://github.com/user-attachments/assets/2f03b437-0452-4f22-9225-e12e10a2b15c)

</details>
 
Now when you want to create a short link, just type `:sh` in url bar and press `spacebar`, then you can paste the URL you want to create short link for and press enter!

<details>
  <summary>Click to See Screen Recording of above steps!</summary>

![Use Shortcut to create short link](https://github.com/user-attachments/assets/bf04838a-09f8-4d30-888c-f6c043328ae4)

</details>

## Shell Completion

Get tab-completion with **one command**:

```bash
shortiepy completion
```

> Restart your shell or reload config (`source ~/.bashrc` for bash OR `source ~/.zshrc` for zsh).
> Fish users: no restart needed!

That's it! Works for bash, zsh, and fish.

## Why

For some reason, when I’m working on things or trying to learn something new, my browser ends up filled with tons of tabs—which makes my laptop-chan angry ~ ₍^.  ̫.^₎

I don’t want to close them or bookmark them. I tried manually copying URLs into a `.txt` file, but then I wished there was a simple way to turn long links into short ones I could use later.

I didn’t want to send anything online, and existing self-hosted URL shorteners felt like overkill for such a small need.

So I made this: a minimal, local-only URL shortener. It started as a single script file and isn’t perfect—but it just works! ~ ദ്ദി/ᐠ｡‸｡ᐟ\


## For Developers

Want to tinker with `shortiepy` or contribute? Here's how to set it up locally:

- Clone the repository locally and change the directory into it:

```bash
git clone https://github.com/CheapNightbot/shortiepy.git && cd shortiepy
```

- Install `shortiepy`:

```bash
uv sync
```

Run the project with `uv run shortiepy`. The project is installed in editable mode, so changes take effect immediately.

### Updating Shell Completions

If you modify CLI commands or options, regenerate completions:

```bash
./scripts/generate-completions.sh
```

> This updates the files in `shortiepy/completions/` directory.
