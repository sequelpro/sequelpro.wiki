# Step Zero: Look for existing reports
* Never create a bug report without looking for existing reports on the same issue first: https://github.com/sequelpro/sequelpro/issues
* Make sure to remove the `is:open` from the search box. Issues may have been fixed, but not included in a release, yet.
* Only search for whole words and try multiple variations. GitHub's search is rather free spirited.
* Do *NOT* post "+1", "Me too!" or similar. Those messages go out to a lot of people via e-mail and apart from annoying everyone, they will **NOT** magically make a fix happen sooner.
* Do not create duplicate issue reports on purpose.

# What must be included
Always include all of the following information: 
> If you don't bother writing a helpful report, we won't bother looking at it, either.

* Your *exact* OS X Version (e.g. `10.9.5 Build 13F1808`)
* Your *exact* Sequel Pro Version (e.g. `1.1.2` or for nightly builds `4703 (27459a4)`)
* The *exact* MySQL server Version (if possible, go to *Database > Show Server Variables*, search for `version` and post all of the results)
* For crashes and exceptions include the full **crash report** or **exception report**
* For hangs/freezes (beachballing) include a sample report:
 * Open *Activity Monitor.app*
 * Select Sequel Pro in the list
 * Go to *View > Sample Application*
 * When done select "Text" from the *View:* dropdown and add the result to the issue report 
* Go to `Console.app` and use the search field to look for any messages from Sequel Pro from around the time when the issue occurred
* A **step by step** explanation of what to do, in order to reproduce the issue.
* How often does the issue occur?
* Does the issue only occur with one MySQL server or is it reproducible with multiple servers?
* For which connection types (Socket, TCP/IP, SSH+TCP/IP, SSL) does the issue occur? 
* If this issue occurs shortly after updating Sequel Pro, check whether an older version is also affected.

# What may be included
* If you feel the issue is difficult to describe, use a [screen capture](https://support.apple.com/kb/ph5882).
* If your issue relates to a certain table, SQL query, input file, etc. include the SQL or file in question. If you can't publicly share it, either use a censored example or [send us the file via e-mail](http://www.sequelpro.com/docs/Contact_the_developers).
* For non-production databases you should always try out a recent [nightly build](http://nightly.sequelpro.com/) to check whether the issue has been fixed already.