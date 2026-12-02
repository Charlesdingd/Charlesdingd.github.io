# Weihang Ding — personal academic website

Live website: https://charlesdingd.github.io/

An English academic website with Home, Experience, Research, and Projects pages. The layout takes inspiration from [Junfei Zhan's academic homepage](https://junfei-z.github.io/): a profile and biography, interests and education, a News timeline, compact publication entries, and detailed experience timelines. This is an original static implementation.

## Files and maintenance

- `index.html`: profile, About Me, interests, education overview, News, and publications.
- `experience.html`: all seven professional/research positions with achievement bullets, three education entries, four certifications, and skills.
- `research.html`: research interests and publications.
- `projects.html`: selected projects.
- `CV_Weihang_Ding.pdf`: academic CV linked from the Download CV card on the homepage. Replace this file to update it.
- `avatar.png`: current GitHub avatar. Replace this file to update the portrait.
- `cover.png`: 1200×630 link-preview image. Every page names it as `og:image` and `twitter:image`, so shared links show it instead of the avatar.
- `style.css`: responsive layout, light/dark themes, and print styles.
- `main.js`: mobile navigation, theme switching, and site search.
- `search-data.js`: local search index; update when content changes.
- `zh.html` and `experience-zh.html`: compatibility redirects to the English pages, preserving URL fragments when JavaScript is enabled.

There is no build dependency. Edit the HTML files and search index together, then commit to `main`. GitHub Pages publishes directly from the repository root. All substantive content is available without JavaScript.

## Content provenance

Professional history, education, certifications, skills, and the journal publication links were transcribed from the owner's [LinkedIn profile](https://www.linkedin.com/in/weihang-ding-2921a52a9/) and the complete Experience, Education, and Certifications sections on September 19, 2026. All seven positions and their 24 achievement bullets are retained, with light formatting and grammar edits.

The EMNLP 2026 Industry Track acceptance follows the owner's [LinkedIn announcement](https://www.linkedin.com/feed/update/urn:li:activity:7497677497669443584/) and Junfei Zhan's homepage. The SGAnalog entry (NeurIPS 2026 Workshop on AI for Chip Design, Best Paper Award) follows its [OpenReview record](https://openreview.net/forum?id=6othT7G4lC) and the workshop program chairs' award notice of November 30, 2026; the FDE-Bench entry, the GMI Cloud and Tencent role titles, and the GMI Cloud achievement bullets follow the owner's CV as of November 3, 2026. News dates are shown at month precision. No unavailable paper PDF, CV, Google Scholar profile, or paper code link is invented.

The `alpha-evolve-loop` description follows its [public README](https://github.com/Charlesdingd/alpha-evolve-loop). The `trustingdata.ai` description follows the Stanford experience entry. The avatar is from the owner's [public GitHub profile](https://github.com/Charlesdingd).

## Organization images

The locally hosted `logo-*.jpg` files come from the official organization pages linked from the owner's LinkedIn Experience and Education records. The exception is `logo-stanford.jpg`, the Stanford block S from stanford.edu (its 180×180 touch icon, scaled to 100×100), which links to Stanford University's LinkedIn page. The homepage includes company logos and university logos; the full Experience page includes all seven organizations and all three schools. Each logo links to its corresponding organization page. Marks belong to their respective organizations and identify the owner's work or education history.

The Chengdu Foreign Languages School image is displayed as its central emblem through a CSS clip, with the school name written in English beside it, to preserve the English-only presentation. Logo files are hosted with the site instead of relying on expiring LinkedIn CDN URLs.

## Technical writing

The owner identified the September 16, 2026 GMI Cloud article [Dynamic Model Escalation for Coding Agents: A GMI Router Experiment Across Two Harnesses](https://www.gmicloud.ai/en/blog/dynamic-model-escalation-for-coding-agents-a-gmi-router-experiment-across-two-harnesses) as their own technical writing. The homepage links to it under Technical Writing and News; the GMI Cloud experience entry also links to it. The title, publication date, and short experimental summary follow the original article. The external page displays Roan Weigert in its byline; the portfolio entry shows the publisher and date without adding an unverified author list or a sole-authorship claim.
