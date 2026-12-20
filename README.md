# GitDocumentDB Web Site

https://sosuisen.github.io/git-documentdb/

The site is published from the `gh-pages` branch of [sosuisen/git-documentdb](https://github.com/sosuisen/git-documentdb).

## Build and deploy

This site uses an old Docusaurus. It needs the legacy OpenSSL provider on Node.js 17 or later.

```bash
npm install
NODE_OPTIONS=--openssl-legacy-provider npm run build
NODE_OPTIONS=--openssl-legacy-provider GIT_USER=sosuisen npm run deploy
```
