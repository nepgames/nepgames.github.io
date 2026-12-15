# NepGames website — GitHub Pages deployment

The files inside site/ are the public website. Upload the **contents** of site/ (not the containing folder) into the root of your public GitHub Pages repository. The design is responsive, static HTML/CSS, with no build tools, scripts, trackers or external assets.

## BEFORE publishing — review the privacy policy

This is a draft tailored to the intended Android SlingSum release with Google AdMob and contact nepnepthrys@gmail.com, confirmed by the developer. It has not been checked against the actual release AAB, source code, SDKs or target audience, and is not a legal compliance certification.

Confirm the following and amend the HTML before publishing:
- NepGames is the actual developer identity you want to disclose; SlingSum is the exact app name.
- Local saves, scores and settings are the only gameplay data, and there is no account, server-side gameplay data, analytics SDK, crash reporting SDK or other integration beyond what the policy says.
- Confirm Android backup configuration and whether uninstall/clear storage behaves as described.
- Confirm Google Mobile Ads SDK version, AD_ID permission, consent configuration, personalized/nonpersonalized ads and all mediation partners. Add specific additional providers and disclosures as necessary. Do not publish an AdMob policy for an ad-free build; revise the policy for the actual version.
- Implement consent and a privacy-options entry where required before requesting ads. Do not claim a settings control that is not implemented.
- Confirm target age groups and whether children are included, then update the children's section and implement suitable ad and age settings. This draft does not assert a particular target age.
- Confirm security measures, support email handling, data retention and deletion process; the draft proposes retaining support messages only for operational/legal needs. Put that policy into practice and decide any actual retention periods. Confirm the app and website are accurately described.
- Update the policy date if publishing on a later date.
- Match Google Play Data safety and Advertising ID answers to the actual release build.

References:
- Google Play User Data policy: https://support.google.com/googleplay/android-developer/answer/10144311
- Google Mobile Ads SDK Android data disclosure: https://developers.google.com/admob/android/privacy/play-data-disclosure
- AdMob consent guidance: https://developers.google.com/admob/android/privacy
- GitHub Pages publishing: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Deploy
1. Create a public repo named USERNAME.github.io (substitute the actual account or organization name). An existing Pages repository can also host these files.
2. Upload the contents of site/: index.html, assets/, slingsum/, and .nojekyll (optional for these plain HTML files). Commit.
3. Settings > Pages > Build and deployment > Deploy from a branch > main > /(root) > Save.
4. Once live, verify the homepage, privacy and support pages in an incognito browser, including HTTPS, no sign-in and correct contact email.
5. Copy the actual privacy URL to Google Play Console and link it within SlingSum Settings.

For a user/organization Pages site, expected URL: https://USERNAME.github.io/slingsum/privacy.html
For a project Pages site, expected URL: https://USERNAME.github.io/REPOSITORY/slingsum/privacy.html

No repository was created and no content has been published by this package.

## Extend for future games
Create a new subfolder per game (e.g. dealusion/ or wheelwork/) and add its actual privacy/support content and links to index.html. Shared CSS is in assets/site.css. Do not reuse another game's policy without checking its data practices.

The homepage's board illustration is CSS artwork, not a game screenshot. Add a store link when the real listing is live.
