# simonpolan.com

Personal static website of Šimon Polan, hosted on GitHub Pages at https://simonpolan.com.

Plain HTML + CSS, no build step.

## Run locally

```powershell
python -m http.server 8080
```

Then open http://localhost:8080.

## Publish on GitHub Pages

1. Push `main` to `github.com/simonpolan/simonpolancom`.
2. Repo **Settings → Pages**: Source = *Deploy from a branch*, Branch = `main` / `(root)`.
3. Custom domain = `simonpolan.com` (the `CNAME` file already sets it). After DNS works, tick **Enforce HTTPS**.

## DNS records (at your domain registrar)

| Type  | Host / Name | Value                 |
|-------|-------------|-----------------------|
| A     | `@`         | `185.199.108.153`     |
| A     | `@`         | `185.199.109.153`     |
| A     | `@`         | `185.199.110.153`     |
| A     | `@`         | `185.199.111.153`     |
| AAAA  | `@`         | `2606:50c0:8000::153` |
| AAAA  | `@`         | `2606:50c0:8001::153` |
| AAAA  | `@`         | `2606:50c0:8002::153` |
| AAAA  | `@`         | `2606:50c0:8003::153` |
| CNAME | `www`       | `simonpolan.github.io` |

Remove any other existing A/AAAA/CNAME records for `@` and `www` (e.g. registrar parking).

Optional but recommended: verify the domain in your GitHub account (**Settings → Pages → Add a domain**) to protect it from takeover. GitHub gives you a TXT record to add.
