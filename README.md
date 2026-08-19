![Seneca](http://senecajs.org/files/assets/seneca-logo.png)
> A [Seneca.js](http://senecajs.org) plugin

# @seneca/azure-env

[![npm version](https://img.shields.io/npm/v/@seneca/gateway.svg)](https://npmjs.com/package/@seneca/gateway)
[![build](https://github.com/senecajs/seneca-azure-env/actions/workflows/build.yml/badge.svg)](https://github.com/senecajs/seneca-azure-env/actions/workflows/build.yml)
[![Coverage Status](https://coveralls.io/repos/github/senecajs/seneca-gateway/badge.svg?branch=main)](https://coveralls.io/github/senecajs/seneca-gateway?branch=main)
[![Known Vulnerabilities](https://snyk.io/test/github/senecajs/seneca-gateway/badge.svg)](https://snyk.io/test/github/senecajs/seneca-gateway)

| ![Voxgig](https://www.voxgig.com/res/img/vgt01r.png) | This open source module is sponsored and supported by [Voxgig](https://www.voxgig.com). |
|---|---|

Load environment variables from Azure Key Vault into the Seneca plugin system.

## Install

```sh
npm install @seneca/azure-env
```

## Quick Example

```js
require('seneca')()
  .use('@seneca/azure-env')
```

## More Examples

See [test/](test/) for more usage examples.

## How-to

### How to run tests

```sh
npm run test
```

## Motivation

A [Seneca.js](http://senecajs.org) plugin for loading secrets and configuration from Azure Key Vault.

## Support

If you're using this module and need help, you can:

- Post a [github issue](https://github.com/senecajs/seneca-azure-env/issues)
- Tweet to [@senecajs](http://twitter.com/senecajs)
- Ask on the [Gitter](https://gitter.im/senecajs/seneca)

## API

See [source](https://github.com/senecajs/seneca-azure-env) for API details.

## Contributing

The [Senecajs org](https://github.com/senecajs/) encourages open participation. If you feel you can help in any way, be it with documentation, examples, extra testing, or new features please get in touch.

## Background

Part of the [Senecajs org](https://github.com/senecajs/).
