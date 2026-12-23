# CRT Audio Sculptures — CORS proxy

`proxy.js` forwards browser requests to YouTube/Google APIs and adds CORS headers.
It also resolves audio stream URLs with `yt-dlp`.

## Run it locally

```bash
node proxy.js            # port 8080
PORT=9000 node proxy.js  # another port
```

Test it: open `http://localhost:8080/ping`. It must return `pong`.

## Run it on GitHub Actions

The workflow is in `.github/workflows/proxy.yml`.

1. Push this repo to GitHub.
2. Open the repo, then **Actions → proxy → Run workflow**.
3. Open the run. The **Summary** page shows the public URL, like
   `https://random-words.trycloudflare.com`.
4. Test it: open `<URL>/ping`. It must return `pong`.
5. In your HTML app, set the proxy base URL (`LOCAL_PROXY`) to that URL.

## If `/stream/<videoId>` returns "Sign in to confirm you're not a bot"

YouTube sometimes sends this check for one video, one client, or one IP.

- **Client fallback (automatic).** `proxy.js` tries the default yt-dlp client,
  then `ios_music`, then `web_embedded`. Some videos fail on every client
  except one. `web_embedded` returns only a muxed MP4 with audio, which still
  plays in an audio element. Set `YTDLP_PLAYER_CLIENT=ios_music` to force one
  client.
- **JavaScript runtime.** `proxy.js` uses Node.js 22+ as the runtime when it
  can. Else install Deno (`deno`), which `yt-dlp` finds by itself.
- **Sign-in check.** If all clients fail, use cookies from a signed-in YouTube
  account. Use a throwaway account: YouTube can block the account that sends
  these cookies.

**Local run, read cookies from a browser:**

```bash
YTDLP_COOKIES_FROM_BROWSER=chrome node proxy.js
# or edge, firefox, brave
```

Close the browser first if Windows locks the cookie file.

**With a cookies.txt file** (export it with a browser extension in Netscape
format):

```bash
YTDLP_COOKIES_FILE=cookies.txt node proxy.js
```

**On GitHub Actions:** paste the full `cookies.txt` content into the repo
secret `YTDLP_COOKIES`. The workflow writes it to a file on the runner.
Cookies expire, so replace the secret when the error comes back.

A GitHub secret holds about 48 KB at most. A `cookies.txt` file is often
bigger. Then store it compressed as one line of gzip + base64:

```bash
gzip -c cookies.txt | base64 -w0 > cookies.b64
```

Paste the content of `cookies.b64` (one long line) into the secret. The
workflow sees that it is not plain text and decodes it back to `cookies.txt`.

Smaller option: keep only the lines for YouTube. This often fits plain text:

```bash
grep -E '^#|youtube\.com' cookies.txt > cookies-small.txt
wc -c cookies-small.txt
```

## Limits

- The tunnel URL is random on each run. It changes every time the workflow starts.
- A job stops after about 6 hours. The schedule restarts it every 5 hours.
- Scheduled workflows start late sometimes. GitHub turns schedules off after
  60 days with no repo activity.
- Private repos spend Actions minutes. Public repos use free minutes.
- The proxy forwards to any `__host`. Anyone with the URL can use it as an open
  proxy. Share the URL only with people you trust.

## Fixed URL (optional)

A quick tunnel gives a new URL each run. For a fixed URL, make a named tunnel in
Cloudflare, store its token as the repo secret `CLOUDFLARED_TOKEN`, and change the
tunnel line in the workflow to:

```yaml
cloudflared tunnel run --token ${{ secrets.CLOUDFLARED_TOKEN }} > cf.log 2>&1 &
```

Then `LOCAL_PROXY` in your HTML app never changes.
