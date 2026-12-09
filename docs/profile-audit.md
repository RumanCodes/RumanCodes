# GitHub profile audit and design

Reviewed December 9, 2026.

## Profile revision

The current draft leads with WordPress product engineering and AI-assisted workflows. Authenticated GitHub review confirmed Ruman-authored pull requests across FluentBooking, FluentCRM, FluentCart, and Fluent Forms. The private agent project READMEs corroborate the scope of the support and development workflows. The principal-engineer role on `wpmn-dev-agent` reflects Ruman’s description of his role on that project. The support workflow documents automated investigation and drafting with human review. A measured automation rate, scope, and reporting period were unavailable in the materials reviewed. [Fluent products](https://wpmanageninja.com/all-products/)

The WordPress 7.2 release announcement credits Ruman Ahmed and links to `algorithmsunlocks`. The official WordCamp Sylhet 2026 organizers page also lists Ruman Ahmed. Both sources are linked in the profile alongside the earlier WordPress and WordCamp credits. [WordPress 7.2 release credits](https://wordpress.org/news/2026/12/vince/) · [WordCamp Sylhet 2026 organizers](https://sylhet.wordcamp.org/2026/organizers/)

The featured projects now include the **WordPress Core Contribution Agent**, a Claude Code workflow that requires human approval to submit changes, and **Viral Feed**, a Node.js and Express app for collecting and browsing high-engagement Facebook posts. Both projects have public source. Viral Feed also has a reachable demo. [Core Contribution Agent](https://github.com/RumanCodes/wp-core-agent) · [Viral Feed source](https://github.com/RumanCodes/fb-viral-feed) · [Viral Feed demo](https://viral-feed-flame.vercel.app/)

## What the public profile shows

The clearest professional story is WordPress engineering informed by technical support. The work ranges from mail-provider integration and plugin admin interfaces to release testing, support documentation, and plugins published on WordPress.org. The Node.js CLI and the 3D GitHub project broaden that story into developer tooling and full-stack prototypes. [GitHub profile](https://github.com/RumanCodes) · [WordPress.org contributor profile](https://profiles.wordpress.org/algorithmsunlocks/)

The original README identified Ruman Ahmed, PHP and JavaScript, WordPress, technical support, and automation. Four overlapping titles and two icon tables delayed the evidence. The repository table gave forks, a mirror, and upstream work the same visual weight. The redesign uses that space for specific project and contribution links. GitHub already provides a native contribution calendar and activity history. [GitHub profile](https://github.com/RumanCodes) · [GitHub profile documentation](https://docs.github.com/en/account-and-profile/concepts/personal-profile)

The public API listed **66 repositories**, including **18 GitHub-marked forks**. The main reported languages were PHP (25), HTML (10), and JavaScript (8). GitHub returned no primary language for 12 repositories. I checked metadata across all 66, inspected the default-branch `README.md` when present at that path, and read source files, manifests, entry points, or PR file lists for the projects and contributions shortlisted below. Repository language statistics also include upstream code and are weak evidence of individual skills. [GitHub repository API](https://api.github.com/users/RumanCodes/repos?per_page=100) · [Public repositories](https://github.com/RumanCodes?tab=repositories)

### Current pins

| Pin | What it demonstrates | Recommendation |
| --- | --- | --- |
| [flutter-lms-native-apps](https://github.com/RumanCodes/flutter-lms-native-apps) | The `pubspec.yaml` and app tree identify a Dart/Flutter project. The README credits two student authors. | Keep as academic work and credit both authors whenever featured. |
| [student-management-software](https://github.com/RumanCodes/student-management-software) | The README and PHP entry point show a university project covering registration, fee administration, and student services. The repository contains a SQL schema and PHPMailer. | Keep as an academic PHP example. Current work makes a stronger first pin. |
| [fluent-smtp](https://github.com/RumanCodes/fluent-smtp) | This PHP/WordPress repository is a fork. The strongest evidence is in the upstream provider fixes and their merged PRs. | Prefer the upstream pin if GitHub offers it and use exact PR links in the README. |

### Professional and upstream contributions

| Project | Direct evidence and status |
| --- | --- |
| FluentSMTP | Merged changes include SendGrid EU-region selection in PHP and Vue, preservation of HTML and multipart bodies through Mailgun, and fallback persistence for failed send logs. [SendGrid](https://github.com/WPManageNinja/fluent-smtp/pull/481) · [Mailgun](https://github.com/WPManageNinja/fluent-smtp/pull/482) · [Failed logs](https://github.com/WPManageNinja/fluent-smtp/pull/500) |
| FluentSecurity / FluentAuth | A merged change made signup verification email customization available in the admin. The PR touches PHP handlers and services, Vue views, and two unit-test files. [Merged PR](https://github.com/WPManageNinja/fluent-security/pull/149) |
| FluentSnippets | Merged editor RTL and snippet-rendering fixes in WPManageNinja’s `easy-code-manager` repository. [RTL editor](https://github.com/WPManageNinja/easy-code-manager/pull/46) · [Snippet output](https://github.com/WPManageNinja/easy-code-manager/pull/45) |
| WordPress Core and Gutenberg | The WordPress.org profile and 6.3 credits identify `algorithmsunlocks` as a Core contributor. The installer PHPUnit PR is an open proposal that credits the original implementation to another contributor. Public records also show a Gutenberg preview issue report. [WordPress profile](https://profiles.wordpress.org/algorithmsunlocks/) · [6.3 credits record](https://meta.trac.wordpress.org/changeset/12818) · [PHPUnit proposal](https://github.com/WordPress/wordpress-develop/pull/13921) · [Gutenberg report](https://github.com/WordPress/gutenberg/issues/52438) |
| EmDash | Authored a mobile navbar issue and a merged fix in the upstream Astro blog templates. [Issue](https://github.com/emdash-cms/emdash/issues/682) · [Merged PR](https://github.com/emdash-cms/emdash/pull/683) |
| Fluent Forms and FluentCRM | Merged developer documentation changes cover a duplicated Fluent Forms upload filter entry and FluentCRM filter-hook documentation. [Fluent Forms PR](https://github.com/fluentform/fluentform-developer-docs/pull/7) · [FluentCRM PR](https://github.com/FluentCRM/fluent-crm-developers-docs/pull/34) |
| Ruflo | The open upstream PR proposes a visualizer and observability dashboard. The upstream project and its fork have separate provenance. [Open PR](https://github.com/ruvnet/ruflo/pull/1950) |

The WordPress.org account also shows public support activity and WordCamp organizing. The GitHub profile lists WPManageNinja and Sylhet, Bangladesh. Together these substantiate the README’s support-engineering positioning without requiring an unverified job title, tenure, or product-ownership claim. [WordPress.org profile](https://profiles.wordpress.org/algorithmsunlocks/) · [WordCamp Sylhet 2024](https://sylhet.wordcamp.org/2024/organizers/) · [GitHub profile metadata](https://api.github.com/users/RumanCodes)

## Recommended repository categorization

| Category | Evidence and presentation |
| --- | --- |
| **Published WordPress plugins** | Feature **Transfer Press** and **Payment Analytics for Fluent Forms**. WordPress.org credits Ruman Ahmed as the developer and hosts their public SVN source. Transfer Press uses a PHP plugin entry point and Vue/Vite admin build. PayTails is a PHP add-on that reports on Fluent Forms payments. The older Suite-Press GitHub links returned 404 publicly. [Transfer Press listing](https://wordpress.org/plugins/transfer-press/) · [Transfer source](https://plugins.svn.wordpress.org/transfer-press/trunk/) · [Payment Analytics listing](https://wordpress.org/plugins/ppa-for-fluentforms/) · [Payment source](https://plugins.svn.wordpress.org/ppa-for-fluentforms/trunk/) |
| **Developer and support tools** | The **Support Snippet Manager** commit history attributes the initial implementation to RumanCodes. Its MV3 manifest, popup storage code, and content script support the featured description. The **Claude Code Optimizer Pro** commits and npm registry substantiate authorship and publication. `wp-plugin-init` is a checked-in Node CLI that copies and customizes a PHP/Composer/Vue/Vite template. Its npm record currently has no installable version, so the repository is the usable reference. `file-size-pretty` has a published npm record naming Ruman Ahmed, even though the previous GitHub URL no longer resolves publicly. [Snippet Manager](https://github.com/RumanCodes/snippet-manager-browser-extension) · [Optimizer repository](https://github.com/RumanCodes/claude-code-optimizer-pro) · [Optimizer package metadata](https://registry.npmjs.org/claude-code-optimizer-pro/latest) · [Scaffolder](https://github.com/RumanCodes/wp-plugin-init) · [file-size-pretty package metadata](https://registry.npmjs.org/file-size-pretty/latest) |
| **Full-stack prototypes** | **GitHub Workforce** uses Next.js, Three.js, NestJS, and PostgreSQL. RumanCodes authored both visible commits. The walkthrough uses simulated activity, and the README records the validation scope. **Notebook** is another example with React, TypeScript, TipTap, and IndexedDB. [Workforce](https://github.com/RumanCodes/3D-github-workforce) · [Notebook](https://github.com/RumanCodes/notebook) |
| **Workflow and integration experiments** | Keep `wp-core-agent` as a documented human-supervised contribution workflow. `WPManage-Ninja` contains custom snippets and integrations for existing plugins, separate from the upstream product code. `fluent-content` documents a WordPress content-generation prototype. `fluent-dashboard` and `fluent-migrator` currently read as starter projects, with boilerplate setup instructions in their default-branch READMEs. [Contribution workflow](https://github.com/RumanCodes/wp-core-agent) · [Integration snippets](https://github.com/RumanCodes/WPManage-Ninja) · [Fluent Content](https://github.com/RumanCodes/fluent-content) · [Fluent Dashboard](https://github.com/RumanCodes/fluent-dashboard) · [Fluent Migrator](https://github.com/RumanCodes/fluent-migrator) |
| **Forks and mirrors** | Use the original organizations and PR URLs for contributions to WordPress, FluentSMTP, FluentSnippets, EmDash, and Ruflo. The `wordpress-develop` fork copies the upstream Git repository, which itself mirrors WordPress Subversion. WooCommerce and Fluent Forms forks also retain their upstream identity. [WordPress fork](https://github.com/RumanCodes/wordpress-develop) · [EmDash fork](https://github.com/RumanCodes/emdash) · [WooCommerce fork](https://github.com/RumanCodes/woocommerce) |
| **Academic work and learning** | Keep the Flutter LMS and PHP student system as academic examples. Repositories such as `LearnPHP`, `laravel-resume-web`, and the older standalone HTML and PHP exercises show learning breadth. Keep the profile’s first screen focused on recent product and upstream work. [LearnPHP](https://github.com/RumanCodes/LearnPHP) · [Laravel resume project](https://github.com/RumanCodes/laravel-resume-web) |

Suggested pin order is **WordPress Core Contribution Agent**, **Claude Code Optimizer Pro**, **Viral Feed**, and **upstream FluentSMTP** if the pin picker offers it. **wp-plugin-init** is a public tooling alternative. Relevant repository topics include `technical-support`, `developer-tools`, `wordpress-plugin`, and `cli`. [GitHub pinning documentation](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/pinning-items-to-your-profile)

## Positioning and contact

**Headline**

Software Engineer · WordPress Products & AI Workflows

**Introduction**

I build WordPress plugins and AI-assisted workflows for engineering and support teams.

The PHP and JavaScript evidence leads. Full-stack development and AI-assisted engineering are visible through named projects and implementations. The professional description ties the support role to public fixes and gives readers concrete changes to evaluate.

| Contact | Verification and decision |
| --- | --- |
| Email | The existing public README and the npm maintainer record show the same address. The README keeps it as a `mailto:` link. Deliverability was outside the check. [Published maintainer metadata](https://registry.npmjs.org/claude-code-optimizer-pro) |
| WordPress.org | The public profile links back to RumanCodes and lists both the published plugins and contribution activity. It serves as the primary professional profile link. [WordPress.org profile](https://profiles.wordpress.org/algorithmsunlocks/) |
| LinkedIn | The old README supplied `linkedin.com/in/ruman-ahmed-38132a26b/`. Signed-out checks were blocked by LinkedIn’s sign-in wall, so the exact destination could not be confirmed for the final README. |
| Website | `suitepress.org/me` returned 404, and `suitepress.org` served a domain parking page. A historical WordCamp listing referenced `algounlocks.com`, which did not resolve during the check. The README links to the verified WordPress.org profile. [WordCamp Asia listing](https://asia.wordcamp.org/2025/attendees/) |

## Design research and concepts

- **Brittany Chiang** places the role and specialty directly under the name. The dark navy presentation gives projects room for one-sentence summaries and readable stack details. The immediately visible contact links inform the compact hero, while GitHub’s native layout supplies the typography and spacing. [Brittany Chiang’s portfolio](https://brittanychiang.com/)
- **Anthony Fu** uses a compact linked profile README and lets GitHub’s pins carry much of the project discovery. His personal site gives separate verbs to creation, current work, team membership, and maintenance. That precision informed the author and contributor language in this redesign. [GitHub profile](https://github.com/antfu) · [Anthony Fu’s portfolio](https://antfu.me/)
- **Simon Willison** makes dated work visible through links to releases and writing. For this profile, the analogous evidence is a short collection of first-party PRs, alongside GitHub’s standard activity graph. [Simon Willison’s GitHub profile](https://github.com/simonw)
- **Linear** uses a dark, restrained interface palette and visual explanations of the product. Its Method pages use a simple hierarchy to organize dense material. The README borrows the clarity of a single workflow illustration and plain section headings. [Linear](https://linear.app/) · [The Linear Method](https://linear.app/method)

| Concept | Visual identity and layout | Strengths and limitations |
| --- | --- | --- |
| **Modern Minimal Engineering Portfolio** | Neutral GitHub-native typography, one blue accent, a shallow masthead, and compact project entries immediately below the introduction. | Easy to scan and maintain at all widths. The visual identity depends heavily on the copy and looks similar to many text-led profiles. |
| **Dark Developer Dashboard** | Charcoal panels, electric blue and violet, terminal-style typography, and distinct tiles for products, PRs, and native activity links. | Visually cohesive and suited to technical tooling. Responsive columns and theme-aware cards are difficult to maintain within GitHub’s sanitized README renderer. A dashboard’s emphasis on metrics would also pull attention away from the linked work. |
| **Editorial portfolio with terminal-inspired art** | A full-width navy masthead combines large display type with an agent workflow illustration. Two internal-work cards and four linked project cards occupy two columns where space allows. Compact credential cards sit above a Markdown table of upstream work. | Readers can scan the work and open featured projects, official credits, or individual PRs. Cards stack on narrow screens, and technical details are available in a native disclosure section. **Selected.** |

The revised direction puts Ruman’s name and an agent workflow illustration in a full-width SVG masthead. Navy, blue, violet, and mint carry through the work, project, and credential cards. Each card includes descriptive alt text. Section headings, professional roles, contribution links, navigation, and contact information remain accessible in GitHub’s native layout. [GitHub formatting and image documentation](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) · [GitHub markup sanitization](https://github.com/github/markup#github-markup)
