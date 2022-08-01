## Status update for Aug 1 HfLA Guides Team Meeting:
* Reviewed 10 npmjs packages identified using search term "googledocs markdown".  Other searches did not yield as many results.
* One clear winner: https://www.npmjs.com/package/gatsby-source-gdocs2md which is based on a fork of https://github.com/cedricdelpoux/gatsby-source-google-docsP
* 60 results when search GitHub.  Reviewed 32 written in JavaScript.  None met the requirements satisfied by gatsby-source-gdocs2md and most had very minimal readme.
* Based on this, archived repository used up to that point and started with new repository.  Investigating whether to use separate repository or make part of HfLA - leaning towards making part of HfLA website.

## googledocs markdown package info

### General Info
Using https://www.npmjs.com/package/gatsby-source-gdocs2md which is based on a fork of https://github.com/cedricdelpoux/gatsby-source-google-docs  
* status of package maintenance
  * original repository is maintained
  * fork and package are not maintained - working with owner of original repository
  * fork was created in Mar, 2021
    * bulk of work was done Oct 2020 to Mar 2021
    * lots of updates done since then
  * owner got back to me within a day after logging some documentation issues
* satisfies main requirements
  * converts individual Google Document to markdown
  * supports all Google Docs elements listed in initial requirements (bullets, images, tables, etc)
  * converts all Google Documents from a specified Google Directory and its subdirectory to a specified local directory
* bonus points
  * automates granting of privileges to Google Cloud Project (GCP) and creation of token file
  * thorough README

### License

https://github.com/cedricdelpoux/gatsby-source-google-docs/blob/master/LICENCE.md

LICENSE.md summarizes the MIT license instead of showing actual license.

MIT License
A short and simple permissive license with conditions only requiring preservation of copyright and license notices. Licensed works, modifications, and larger works may be distributed under different terms and without source code.

### Questions
- Google Drive for all guides?
- What will guides list look like?
