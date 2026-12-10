# Website Launch Checker

Check any website before it goes live, against a 15-point launch checklist plus extra checks for its type, and get a pass or fail report with evidence and fixes.

Give Claude a site URL, a demo link, or a folder of site files, and answer a few questions: what type of site it is, its language, its main goal, whether it sells online, and whether it takes bookings. Claude goes through the 15 core checks, adds the checks that fit the site type, and marks each one with the evidence it found. If something cannot be verified, the report says so instead of guessing.

## The 15 checks, for every website

1. Custom 404 page
2. Unique page titles
3. Meta descriptions
4. Social preview images
5. Image alt text
6. Internal links
7. Sitemap and Google Search Console
8. robots.txt
9. HTTPS everywhere
10. Spam protection on forms
11. Thank-you page after submit
12. Google Analytics
13. Privacy policy, with a cookie note
14. FAQ
15. Only real testimonials

Extra checks cover online stores, portfolios and agencies, blogs, restaurants, clinics and booking sites, landing pages, and SaaS or app sites. The report also gives separate design notes.

## Example prompts

1. "Check my website with website-launch-checker. It is a small business site in English, the main goal is getting leads, it has a contact form, and it does not sell online."
2. "My online store goes live on Friday. Run the launch check on this demo link and list the blockers first."
3. "Here is the folder of my restaurant site files. It is in English and Arabic and takes bookings. Is it ready to publish?"

## How to use it

1. Install the plugin.
2. Give Claude your site URL, demo link, or folder of site files.
3. Answer the questions in plain words: site type, language, main goal, sells online, takes bookings.
4. Read the report. Fix the blockers first: fake testimonials, a form with no spam protection, or a form with no thank-you confirmation always block a Ready verdict.

Two steps need the site owner, and the report lists them separately: Google Search Console and Google Analytics need the owner's Google account, and testimonials must be confirmed as real, with permission to show them.

## Read-only limits

- It checks and reports. It does not redesign or change your site.
- It will not submit a real form or place a real order unless you say it may.
- It will not mark a check as passed without evidence.
- It will not invent testimonials, statistics, or reviews.

## Data handling

This plugin is instructions only. It collects no data, stores no data, and sends nothing to any outside service. It uses only what you share in your Claude conversation.

## Files

- `skills/website-launch-checker/SKILL.md` - the full skill: instructions, checklist, hard rules, and report format.
- `SKILL.md` - the same skill at the repository root, for AI agents that read a root skill file.

## Optional paid version

This free plugin gives the full check. A separate paid version adds a ready fix kit with templates, examples, and a client-ready report:

- Agensi: https://www.agensi.io/skills/website-launch-checker
- PromptBase: https://promptbase.com/skill/websitelaunchchecker

## License

MIT - free to use and adapt. If you improve it, a credit is appreciated but not required.
