# qrscan

Decode one QR code and write its contents to stdout.

## Requirements

- [`uv`](https://docs.astral.sh/uv/) (Python and other dependencies are installed automatically on first run)
- Clipboard image support from Pillow: macOS and Windows work directly; Linux may require `wl-paste` or `xclip`

## Usage

```sh
# Read an image from the clipboard
./qrscan

# Read a PNG or JPEG file
./qrscan input.png
./qrscan input.jpg
```

To run it as `qrscan`, put the script on your `PATH`, for example:

```sh
mkdir -p ~/.local/bin
ln -sf "$PWD/qrscan" ~/.local/bin/qrscan
```

Make sure `~/.local/bin` is in your `PATH`.

Errors go to stderr. The exit status is `0` on success and `1` when the image or QR code cannot be read.
