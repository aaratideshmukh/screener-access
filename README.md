# screener-access

The on/off list for copies of my Screener Volume Change Chrome extension.

Each copy of the extension carries its own code. Every time a Screener page opens, the extension reads [access.txt](access.txt). If its code is listed as `on`, it runs. If its code is `off` or missing, it adds nothing to Screener.

**To switch a copy off:** open `access.txt`, click the pencil icon (Edit), change `on` to `off` on its line, and click **Commit changes**. The change takes effect within about 5 minutes. To switch it back on, change `off` back to `on`.
