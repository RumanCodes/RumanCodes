# Profile README quality assurance

Verified December 9, 2026.

| Area | Result |
| --- | --- |
| Markdown and HTML | Rendered with `cmark-gfm`. One H1, four H2s, nine images, one contribution table, and one expandable details section rendered. All four navigation links reached the intended sections. |
| External links | The 22 verified HTTPS destinations were preserved, including the installation and support-reply fragments. The project cards link to source or plugin listings. The two community cards link to official release and organizer credits. |
| Email | The `mailto:` address matches the prior README and the npm maintainer record. Inbox deliverability is unverified. |
| SVGs | The nine animated SVGs and nine static alternatives parsed as XML. They total 34,679 bytes. Both versions have matching dimensions. |
| Motion | Chromium captured motion in all nine embedded SVGs with GitHub’s image response headers. The icons repeat on a 6.5-second cycle with a pause between pulses. Chromium selected the original static artwork for all nine images when reduced motion was enabled. |
| Desktop and mobile | Chromium passed at 1,100, 390, and 320 CSS pixels in light and dark themes. Cards form two columns on the tested desktop layout and stack on mobile. The contribution table fits at every tested width without horizontal scrolling. |
| Accessibility | Chromium identified the hero heading as “Ruman Ahmed.” All six linked cards have descriptive alt text, and the two community links were checked by accessible name. The contribution table has column headers. Project notes use native disclosure markup. |
| Project and contribution claims | Confirmed WordPress 7.2 and 6.3 credits, WordCamp Sylhet organizer listings, authored PRs across all four named Fluent products, and the documented scope of both private agents. Checked the public project documentation and Viral Feed manifest. The support README documents human review and contains no measured 99% coverage figure. |
| Repository checks | `git diff --check` passed. The published README at `676396b` was backed up before the redesign was applied. |

## Preview and contact notes

- The screenshots use local GitHub Flavored Markdown output and GitHub’s public Primer and theme stylesheets. They cover the README itself.
- LinkedIn’s sign-in wall prevented verification of the old profile URL. The old SuitePress portfolio path returned 404, and the domain root displayed a parking page. The final README uses the verified WordPress.org profile and existing public email address.
- The earlier repository catalog was retrieved before GitHub reached its anonymous API limit. The contributor profile verifies WordPress 6.3, and the WordPress 7.2 announcement links Ruman’s name to the same profile. [WordPress 7.2 credits](https://wordpress.org/news/2026/12/vince/) · [Contributor profile](https://profiles.wordpress.org/algorithmsunlocks/)
