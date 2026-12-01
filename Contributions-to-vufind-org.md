This page contains a list of contributions to vufind-org originated in Tübingen.

| # | Feature | Description  |  VuFind-Version  | Pull Request |
|---|---|---|---|---|
| 1 | SolrMarc performance optimizations (for SolrMarc 3.0) | Compile the indexing specification once, and then apply that "compiled" version to each of the records that need indexing | 3.1 | |
| 2 | Disable Piwik cookies  | Avoid Piwik/Matomo cookies due to GDPR restrictions |  4.0  | [#1309](https://github.com/vufind-org/vufind/pull/1309) |
| 3 | Email Address Verification  | Users need to verify their email address after registering (existing users at next login) |  6.0 | [#1354](https://github.com/vufind-org/vufind/pull/1354) |
| 4 | URL shortener  | Generate shorter URLs when sending links to e.g. search results via email.  | 6.0  | [#1372](https://github.com/vufind-org/vufind/pull/1372) |
| 5 | Metadata Vocabularies  | Add HTML headers in core view, e.g. BEPress, DublinCore, Eprints, HighwirePress (for Google Scholar), PRISM  | 6.1 | [#1529](https://github.com/vufind-org/vufind/pull/1529) |
| 6 | URL shortener redirect optimizations | Use HTML Meta redirects instead of HTTP header if URL is longer than a threshold. | 6.1 | [#1533](https://github.com/vufind-org/vufind/pull/1533) |
| 7 | CAPTCHA plugins | Add multiple additional CAPTCHA variants as alternative to Google ReCaptcha | 7.0 | [#1574](https://github.com/vufind-org/vufind/pull/1574) |
| 8 | JS dependency management | Include a file before / after a defined other file or via priority value (in header or footer) | 8.0 | [#1799](https://github.com/vufind-org/vufind/pull/1799) |
| 9 | Template translations | Allow translated template rendering via view helper | 8.0 | [#1874](https://github.com/vufind-org/vufind/pull/1874) |
| 10 | DDC 23 | Upgrade from DDC 22 to DDC 23 | 8.0 | [#2094](https://github.com/vufind-org/vufind/pull/2094) |
| 11 | RouteGenerator change | Improve mechanism to overwrite nonTabRecordRoutes in subclasses | 9.0 | [#2172](https://github.com/vufind-org/vufind/pull/2172) |
| 12 | DDC 23 translations | Provide translations for DDC 23 and extend translated_facets mechanism | 8.1 | [#2352](https://github.com/vufind-org/vufind/pull/2352) |
| 13 | ConfigManager changes | Fix sanitizing problems of config settings in multithreaded environment | 8.1 | [#2376](https://github.com/vufind-org/vufind/pull/2376) |
| 14 | CachingDownloader | Create generic mechanism for loading content with caching support | 9.0 | [#2422](https://github.com/vufind-org/vufind/pull/2422) |
| 15 | Translations | Translations for VuFind 8.1 | 8.1 | Committed by Demian Katz: [IT](https://github.com/vufind-org/vufind/commit/abd78aecd87d0ddddef5d1491d91351415605ae7#diff-c7924bd40aae6df69a9b8a2c76301b58ce0f25826c0e4776893e6b6154c4f89a) [RU](https://github.com/vufind-org/vufind/commit/0935caf74937123f22bec3a46e90d9249b73a64b#diff-f00da350c8a1ead4e150ccbfbaef5217a1447df5d35c23ec973b756522f7c779) |
| 16 | Headers | Content-Type declaration changes |  | [#2763](https://github.com/vufind-org/vufind/pull/2763) |
| 17 | Authors | Improve Deduplication mechanism | 9.0 | [#2811](https://github.com/vufind-org/vufind/pull/2811) |
| 18 | Translations | Translations for VuFind 9.0 | 9.0 | Committed by Demian Katz: [IT](https://github.com/vufind-org/vufind/commit/1af315b91a4f61ec3b8f3cd511b3acdb583994c0) [RU](https://github.com/vufind-org/vufind/commit/c50eb83672a5581cf529fe6f2b2ba68619d6620a#diff-f00da350c8a1ead4e150ccbfbaef5217a1447df5d35c23ec973b756522f7c779) |
| 19 | Record Links | Bugfix to avoid generating broken links | 9.0 | [#2841](https://github.com/vufind-org/vufind/pull/2841) |
| 20 | Browse | Bugfix to use similar number facets in browse as in facets | 9.0 | [#2968](https://github.com/vufind-org/vufind/pull/2968) |
| 21 | Facets | Add filtering capability to facet list pop-up | 10.0 | [#2991](https://github.com/vufind-org/vufind/pull/2991) |
| 22 | CachingDownloader | Use CachingDownloader in Google + Orb Cover Loaders  | 9.1 | [#2659](https://github.com/vufind-org/vufind/pull/2659) |
| 23 | ImageLink | Fix escaping problem in ImageLink | 10.0 | [#3345](https://github.com/vufind-org/vufind/pull/3345) + [#3429](https://github.com/vufind-org/vufind/pull/3429) |
| 24 | ParamBag | Avoid duplicate parameters after merge | 10.0 | [#3368](https://github.com/vufind-org/vufind/pull/3368) |
| 25 | Sitemap | Add Change Tracker information to Sitemap | 10.0 | [#3641](https://github.com/vufind-org/vufind/pull/3641) |
| 26 | Canonical Links | SEO: Add canonical URLs | 10.0 | [#3655](https://github.com/vufind-org/vufind/pull/3655) |
| 27 | Nofollow in search result toolbar | SEO: Add rel="nofollow" to multiple links | 10.1 | [#3831](https://github.com/vufind-org/vufind/pull/3831) |
| 28 | schema.org: Make default type "Product" depending on ILS | SEO | 10.1 | [#3849](https://github.com/vufind-org/vufind/pull/3849) |
| 29 | Change Tracker | Fix broken batch processing during import | 11.0.4 | [#5211](https://github.com/vufind-org/vufind/pull/5211) |
| 30 | Skeleton Module | Code Generator for Composer Package Templates | dev? | [#5415](https://github.com/vufind-org/vufind/pull/5415) |
| 31 | CachingDownloader | Change params (=headers) passthrough to GuzzleService | 12.0? | [#5824](https://github.com/vufind-org/vufind/pull/5824) |
| 32 | MetadataVocabulary\OpenGraph | Add OpenGraph Metadata to improve copy/pasting links to social media? | dev? | [#6072](https://github.com/vufind-org/vufind/pull/6072) |

The original VuFind changelog can be found here: https://vufind.org/wiki/changelog

Additional information (minor bugfixes, etc.) can be found here:
- Pull Requests: https://github.com/vufind-org/vufind/pulls?q=is%3Apr+author%3Amtrojan-ub
- Commits: https://github.com/vufind-org/vufind/commits?author=mtrojan-ub

## Modules
In addition, there are certain features which are mainly being developed for the german special information services community and therefore being stored in separate modules which can be import into VuFind via [Composer](https://vufind.org/wiki/development:recommended_tools:composer). 
- [BEACONfinder](https://github.com/ubtue/vufind-beacon-finder)
- [Collapse & Expand](https://github.com/ubtue/vufind-collapse-expand)
