# 🖥️ Make Your Own Terminal Banner

Make a custom colored ASCII banner for your Linux terminal using AI. No coding needed. You just change 3 words in a prompt.

Example of what you can get (this one is purple, yours will be your own):

```
██╗   ██╗██╗██████╗ ███████╗██████╗
██║   ██║██║██╔══██╗██╔════╝██╔══██╗
██║   ██║██║██████╔╝█████╗  ██████╔╝
╚██╗ ██╔╝██║██╔═══╝ ██╔══╝  ██╔══██╗
 ╚████╔╝ ██║██║     ███████╗██║  ██║
  ╚═══╝  ╚═╝╚═╝     ╚══════╝╚═╝  ╚═╝

  [ you@your-pc ]  //  quiet. fast. curious.
  Sunday, 20 December 2026
```

---

## Step 1: Copy the prompt

Paste this into ChatGPT, Claude, Gemini, or any AI. **Change the 3 parts in [BRACKETS] first.**

```text
Write a bash script that prints a dark [COLOR] ASCII banner in my Linux terminal.

- Banner text: "[YOUR NAME]" in big block letters (ANSI Shadow style), one string per line in a bash array.
- Each line a different shade of [COLOR] from dark to bright, using 256-color codes in a COLORS array I can edit. Make the lines bold.
- Under it, print: [ $USER@hostname ]  //  [YOUR TAGLINE]
- Under that, print today's date in a dim, darker shade, like: Sunday, 20 December 2026.
- Use printf with \e codes, reset colors after every line, no dependencies, well commented.

Then tell me how to run it and make it show every time I open a terminal.
```

| Replace | With | Example |
|---------|------|---------|
| `[COLOR]` | any color | purple, red, green, blue, cyan |
| `[YOUR NAME]` | your name or handle | NOVA |
| `[YOUR TAGLINE]` | any short line | stay curious. |

## Step 2: Save the script

Save the code the AI gives you as `banner.sh`.

## Step 3: Run it

```bash
chmod +x banner.sh
./banner.sh
```

## Step 4 (optional): Show it every time you open a terminal

```bash
mkdir -p ~/.local/bin
mv banner.sh ~/.local/bin/
echo '~/.local/bin/banner.sh' >> ~/.bashrc
```

Using zsh? Replace `~/.bashrc` with `~/.zshrc`.

Open a new terminal and your banner shows up. 🎉

---

## Tips

- **Change the shade:** edit the numbers in the `COLORS=( ... )` line. Each number is a 256-color code (0 to 255), one per line of the banner.
- **Looks broken?** Use a monospace font like JetBrains Mono or Fira Code.
- **Weird symbols like `\e[1;38;5;53m` showing?** Run it with `bash banner.sh`, not `sh banner.sh`.
- **Don't like the result?** Ask the AI to change it, like "make it brighter" or "use a different font style".
