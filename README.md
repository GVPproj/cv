## Preview over Tailscale

The checked-in `cv.pdf` can be previewed without installing LaTeX. On the host, from this repo, start a loopback-only web server in a directory containing just the PDF:

```sh
preview_dir=$(mktemp -d)
ln -s "$PWD/cv.pdf" "$preview_dir/cv.pdf"
python3 -m http.server 8765 --bind 127.0.0.1 --directory "$preview_dir"
```

In a second terminal on the host, run:

```sh
tailscale serve --bg --https=8445 http://127.0.0.1:8765
```

On your laptop, connect to the same tailnet and open `/cv.pdf` on the HTTPS URL Tailscale prints (for example, `https://<host>.<tailnet>.ts.net:8445/cv.pdf`). Use **Serve**, not **Funnel**, to keep the CV off the public internet. To stop sharing, run `tailscale serve --https=8445 off` and stop the Python server with `Ctrl+C`.

On the current host, the `cv-preview.service` user service already runs the Python server on port `8765`, so there's no need to start it manually. Check it with `systemctl --user status cv-preview.service` and check the URL with `tailscale serve status`.

## Build

On Fedora (including Fedora Asahi Remix), install `latexmk` and the TeX Live packages used by `cv.tex`:

```sh
sudo dnf install latexmk texlive-collection-latex texlive-pdftex \
  texlive-preprint texlive-titlesec texlive-marvosym texlive-enumitem texlive-noto
```

Run `latexmk -pdf cv.tex` for a one-off build. To rebuild on save without opening a viewer on the host, run:

```sh
latexmk -pdf -pvc -view=none cv.tex
```

Edit `cv.tex`, then refresh your laptop's browser after the rebuild finishes.
