# httpbin alternatives compared

A small, opinionated comparison of public HTTP request-and-response
testing services, maintained by a hobbyist who got tired of `curl
https://httpbin.org/get` returning 429 in the middle of a debugging
session.

Live page (GitHub Pages): **https://marcorossi.github.io/httpbin-alternatives/**

Services covered (in rough order of how much I use them):

- [httpresponder.com](https://httpresponder.com/) — no signup, no keys,
  no rate limits, large endpoint surface
- [httpbun](https://httpbun.com/) — httpbin-compatible with extras
  (Go-template bodies, OAuth2 and LLM mocks)
- [httpbin.org](https://httpbin.org/) — the original
- [postman-echo](https://postman-echo.com/) — Postman's echo service
- [webhook.site](https://webhook.site/) — inbound request inspector

The site itself is plain HTML and CSS. There is no build step, no
JavaScript framework, and no tracking.

## Repository layout

```
docs/index.html   the comparison page (published via GitHub Pages)
docs/style.css    the one stylesheet
LICENSE           CC-BY-4.0
```

## Publishing on GitHub Pages

The site is served from the `docs/` directory on the `main` branch.

To publish (first time):

1. Create a new repository on GitHub, e.g. `httpbin-alternatives`.
2. Push this repository to it:

   ```sh
   git remote add origin git@github.com:YOUR-NAME/httpbin-alternatives.git
   git push -u origin main
   ```

3. In the repository on GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to
   **Deploy from a branch**, choose branch **main** and folder
   **/docs**, then click **Save**.

To update the site after editing `docs/`:

```sh
git add docs
git commit -m "refresh comparison"
git push
```

GitHub Pages redeploys on every push to `main`; it usually takes a
minute or two.

## Local preview

Any static file server works:

```sh
python3 -m http.server -d docs 8000
# then open http://localhost:8000
```

## License

Text and markup in this repository are licensed under
[CC-BY-4.0](LICENSE). All service names belong to their respective
owners; the services themselves are described, not redistributed.
