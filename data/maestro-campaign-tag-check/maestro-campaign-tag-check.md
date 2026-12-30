## Testing a redirect

Save the expected URL and the addresses captured by your browser test in a JSON file. Run `node check.mjs example.json` to try the supplied fixture. The second step drops `utm_content`. The third still lacks it and changes the capitalization of `utm_source`.

The command runs locally on Node.js 22 or later. It reads a file or standard input and makes no network requests. Exit code 0 means the tags match, 1 flags a finding and 2 indicates invalid input.

## Pricing

Free and open source under the MIT license.

## Links

- [Source and tests](https://github.com/timkeeeeeen/maestro-campaign-tag-check)
- [Tracking setup and the example URL used in the fixture](https://maestrogtm.com/linkedin-ads-reporting/#set-up-and-test-destination-tracking)
