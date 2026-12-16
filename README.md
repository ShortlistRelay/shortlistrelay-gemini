# ShortlistRelay for Gemini CLI

Compare hiring an SDR, hiring an agency and using an AI subscription. Screen agencies by territory, scope and budget. This extension connects Gemini CLI to the [ShortlistRelay public MCP service](https://shortlistrelay.com/developers).

## Install

```sh
gemini extensions install https://github.com/ShortlistRelay/shortlistrelay-gemini
gemini mcp list
```

Review the manifest before accepting. Restart the CLI after installing. Look for a connected shortlistrelay server. If you already have that server configured, use one connection to avoid duplicate tools.

## Try it

```text
/shortlistrelay:budget Compare a Philippines SDR, an agency and AI for three months on USD 3,000 per month. Value management time at USD 50 per hour.
/shortlistrelay:agencies I am a US buyer seeking a dedicated SDR in Canada for three months at USD 2,000 per month.
```

The first command requests a cost model. The second asks for preliminary matches. Check the billing units, date and linked sources before committing funds. An unknown quote is never a free offer. Benchmarks do not guarantee performance or availability.

## Privacy and limits

The extension has two prompts and allows eight read-only tools at https://shortlistrelay.com/mcp. Tool calls send structured arguments to ShortlistRelay. Use non-sensitive scenarios and omit names, contact details and customer records. No service credentials are required for this endpoint. Two tools can prepare draft text on request. Neither sends email or books meetings. [Privacy policy](https://shortlistrelay.com/privacy)

ShortlistRelay may earn referral fees. The MIT license covers this extension. Linked services and data have their own terms.

## Remove

```sh
gemini extensions uninstall shortlistrelay
```
