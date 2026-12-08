<p align="right">
  <a href="README.md">Português</a> · <strong>English</strong>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,github" alt="HTML, CSS and GitHub" />
</p>

<h1 align="center">luisgazola.github.io</h1>

<p align="center">
  Link page of <strong>Luís Fernando Gazola</strong> — Nostr, cypherpunk, dev and technical support — published at <a href="https://luisgazola.github.io/">luisgazola.github.io</a>. It gathers the Nostr profile, Lightning zaps, GitHub and LinkedIn, and serves the <code>.well-known/nostr.json</code> file that verifies the NIP-05 identifier <code>luisgazola@luisgazola.github.io</code>.
</p>

<p align="center">
  <a href="https://luisgazola.github.io/"><img alt="Site status" src="https://img.shields.io/website?url=https%3A%2F%2Fluisgazola.github.io%2F&style=flat-square&label=site"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-16a34a?style=flat-square"></a>
  <img alt="GitHub Pages" src="https://img.shields.io/badge/GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white">
  <a href="https://njump.me/npub1dx6l4zjvakzhq67w5qdz0gqtv39f7yxnkam3ps282nyewxsl32ss5tgddu"><img alt="Nostr" src="https://img.shields.io/badge/Nostr-NIP--05-8E44AD?style=flat-square"></a>
  <img alt="Lightning" src="https://img.shields.io/badge/zaps-Lightning-F7931A?style=flat-square&logo=lightning&logoColor=white">
</p>

<p align="center">
  <a href="#-getting-started">Getting started</a> ·
  <a href="#️-running-the-tests">Tests</a> ·
  <a href="#-deployment">Deployment</a> ·
  <a href="#️-built-with">Built with</a> ·
  <a href="#️-contributing">Contributing</a> ·
  <a href="#-license">License</a>
</p>

## 🚀 Getting started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

See **[Deployment](#-deployment)** for how the site is published.

### 📋 Prerequisites

Git, a browser and any static HTTP server — for example, Python's:

```bash
python3 --version
```

### 🔧 Installing

Clone the repository and serve the folder:

```bash
git clone https://github.com/luisgazola/luisgazola.github.io.git
cd luisgazola.github.io
python3 -m http.server 8000
```

Open `http://localhost:8000` and check the Nostr verification file:

```bash
curl http://localhost:8000/.well-known/nostr.json
```

## ⚙️ Running the tests

The site has no automated tests.

### 🔩 Break down into end to end tests

After publishing, make sure NIP-05 is still valid — it is what shows the verified badge in Nostr clients:

```bash
curl -s https://luisgazola.github.io/.well-known/nostr.json | jq '.names.luisgazola'
```

The value must be the profile's public key (hex).

### ⌨️ And coding style tests

Validate the HTML and the JSON to keep the page semantic and the verification file well-formed:

```bash
npx --yes html-validate index.html
jq empty .well-known/nostr.json
```

## 📦 Deployment

The site is served by **GitHub Pages** from the `main` branch (root). `.nojekyll` makes sure the `.well-known/` folder is published — without it, Jekyll would skip folders starting with a dot.

## 🛠️ Built with

* HTML5 and CSS3 - Link page, no frameworks
* [NIP-05](https://github.com/nostr-protocol/nips/blob/master/05.md) - Nostr identity verification
* [Lightning Address](https://lightningaddress.com/) - Receiving zaps
* [GitHub Pages](https://pages.github.com/) - Hosting

## 🖇️ Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## 📌 Versioning

We use [SemVer](https://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://github.com/luisgazola/luisgazola.github.io/tags).

## ✒️ Authors

* **Luís Fernando Gazola** - *Initial work* - [luisgazola](https://github.com/luisgazola)

See also the list of [contributors](https://github.com/luisgazola/luisgazola.github.io/graphs/contributors) who participated in this project.

## 📄 License

The site's code is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🎁 Acknowledgements

* Follow me on [Nostr](https://njump.me/npub1dx6l4zjvakzhq67w5qdz0gqtv39f7yxnkam3ps282nyewxsl32ss5tgddu) 🟣;
* Send a zap ⚡;
* Tell other people about this project 📢;
* Say thanks publicly 🫂.

---

<p align="center">
  ⌨️ with ❤️ by <a href="https://github.com/luisgazola">Luís Fernando Gazola</a> 😊
</p>
