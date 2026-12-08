<p align="right">
  <strong>Português</strong> · <a href="README.en-US.md">English</a>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,github" alt="HTML, CSS e GitHub" />
</p>

<h1 align="center">luisgazola.github.io</h1>

<p align="center">
  Página de links de <strong>Luís Fernando Gazola</strong> — Nostr, cypherpunk, dev e suporte técnico — publicada em <a href="https://luisgazola.github.io/">luisgazola.github.io</a>. Reúne o perfil Nostr, o envio de zaps via Lightning, GitHub e LinkedIn, e serve o arquivo <code>.well-known/nostr.json</code> que verifica o identificador NIP-05 <code>luisgazola@luisgazola.github.io</code>.
</p>

<p align="center">
  <a href="https://luisgazola.github.io/"><img alt="Site no ar" src="https://img.shields.io/website?url=https%3A%2F%2Fluisgazola.github.io%2F&style=flat-square&label=site"></a>
  <a href="LICENSE"><img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-16a34a?style=flat-square"></a>
  <img alt="GitHub Pages" src="https://img.shields.io/badge/GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white">
  <a href="https://njump.me/npub1dx6l4zjvakzhq67w5qdz0gqtv39f7yxnkam3ps282nyewxsl32ss5tgddu"><img alt="Nostr" src="https://img.shields.io/badge/Nostr-NIP--05-8E44AD?style=flat-square"></a>
  <img alt="Lightning" src="https://img.shields.io/badge/zaps-Lightning-F7931A?style=flat-square&logo=lightning&logoColor=white">
</p>

<p align="center">
  <a href="#-começando">Começando</a> ·
  <a href="#️-executando-os-testes">Testes</a> ·
  <a href="#-implantação">Implantação</a> ·
  <a href="#️-construído-com">Construído com</a> ·
  <a href="#️-colaborando">Colaborando</a> ·
  <a href="#-licença">Licença</a>
</p>

## 🚀 Começando

Essas instruções permitirão que você obtenha uma cópia do projeto em operação na sua máquina local para fins de desenvolvimento e teste.

Consulte **[Implantação](#-implantação)** para saber como o site é publicado.

### 📋 Pré-requisitos

Git, um navegador e qualquer servidor HTTP estático — por exemplo, o do Python:

```bash
python3 --version
```

### 🔧 Instalação

Clone o repositório e sirva a pasta:

```bash
git clone https://github.com/luisgazola/luisgazola.github.io.git
cd luisgazola.github.io
python3 -m http.server 8000
```

Abra `http://localhost:8000` e confira o arquivo de verificação Nostr:

```bash
curl http://localhost:8000/.well-known/nostr.json
```

## ⚙️ Executando os testes

O site não tem testes automatizados.

### 🔩 Analise os testes de ponta a ponta

Depois de publicar, confirme que o NIP-05 continua válido — é ele que mostra o selo de verificação nos clientes Nostr:

```bash
curl -s https://luisgazola.github.io/.well-known/nostr.json | jq '.names.luisgazola'
```

O valor deve ser a chave pública (hex) do perfil.

### ⌨️ E testes de estilo de codificação

Valide o HTML e o JSON para manter a página semântica e o arquivo de verificação bem formado:

```bash
npx --yes html-validate index.html
jq empty .well-known/nostr.json
```

## 📦 Implantação

O site é servido pelo **GitHub Pages** a partir da branch `main` (raiz). O `.nojekyll` garante que a pasta `.well-known/` seja publicada — sem ele, o Jekyll ignoraria pastas que começam com ponto.

## 🛠️ Construído com

* HTML5 e CSS3 - Página de links, sem frameworks
* [NIP-05](https://github.com/nostr-protocol/nips/blob/master/05.md) - Verificação de identidade no Nostr
* [Lightning Address](https://lightningaddress.com/) - Recebimento de zaps
* [GitHub Pages](https://pages.github.com/) - Hospedagem

## 🖇️ Colaborando

Por favor, leia o [CONTRIBUTING.md](CONTRIBUTING.md) para obter detalhes sobre o nosso código de conduta e o processo para nos enviar pull requests.

## 📌 Versão

Nós usamos [SemVer](https://semver.org/lang/pt-BR/) para controle de versão. Para as versões disponíveis, observe as [tags neste repositório](https://github.com/luisgazola/luisgazola.github.io/tags).

## ✒️ Autores

* **Luís Fernando Gazola** - *Trabalho inicial* - [luisgazola](https://github.com/luisgazola)

Você também pode ver a lista de todos os [colaboradores](https://github.com/luisgazola/luisgazola.github.io/graphs/contributors) que participaram deste projeto.

## 📄 Licença

O código deste site está sob a licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 🎁 Expressões de gratidão

* Me siga no [Nostr](https://njump.me/npub1dx6l4zjvakzhq67w5qdz0gqtv39f7yxnkam3ps282nyewxsl32ss5tgddu) 🟣;
* Mande um zap ⚡;
* Conte a outras pessoas sobre este projeto 📢;
* Um agradecimento publicamente 🫂.

---

<p align="center">
  ⌨️ com ❤️ por <a href="https://github.com/luisgazola">Luís Fernando Gazola</a> 😊
</p>
