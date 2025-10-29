#### Install

Run:

```bash
./install
```

In case the `sldl` process keeps getting killed:

```bash
codesign --force --deep --sign - ./sldl
```

#### Config

Create `sldl.conf` in `~/.config/sldl/sldl.conf`

**Example**:

```ini
username = <soulseek_username>
password = <soulseek_password>

fast-search = true
pref-format = flac,mp3
min-bitrate = 320
concurrent-downloads = 4
strict-conditions = true
```

#### Usage

To download a spotify playlist, run:

```bash
sldl-spotify-playlist <spotify-playlist-url>
```
