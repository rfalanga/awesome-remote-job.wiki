# Welcome to the awesome-remote-job wiki!

I've been wanting to fix the error that occurs sometimes when I sync this repo with the parent repo, but now I doubt I can do that. Here's what GitHub Copilot said when it analyzed what went wrong:

The failing job in your Ruby workflow completed with exit code 1 after running awesome_bot on README.md. This usually means awesome_bot found broken or problematic links.

To resolve the issue:

1. Run awesome_bot locally with the same command from your workflow:
   ```
   gem install awesome_bot
   awesome_bot README.md --allow-ssl -a 301,302,307,308,429,502,403 -w xbmc/xbmc,swiftui/fruta,shift.infinite.red,skipthedrive.com
   ```
2. Review the output for any failed links or errors.
3. Fix or remove the problematic links in README.md.
4. Commit your changes and push again to trigger a new workflow run.

If some links are flagged but are known to be false positives or intermittently unavailable, consider adding them to the allowlist (the -w flag in your workflow). Update the command in your workflow file [.github/workflows/check.yml (ref)](https://github.com/rfalanga/awesome-remote-job/blob/2c47cfc74b3096a3c2712cf9ba3b0b2c5934759a/.github/workflows/check.yml) as needed.

Example: To allow another domain, add it to the -w list:
```
awesome_bot README.md --allow-ssl -a 301,302,307,308,429,502,403 -w xbmc/xbmc,swiftui/fruta,shift.infinite.red,skipthedrive.com,example.com
```

Once all broken links are fixed or allowlisted, your workflow should pass.

## Today (10/19/2025) I enabled Issues for this repository

I'll use issues to track which remote companies I am interested in

## Today (8/18/2026) I moved the details from an issue

I discovered that I have not done anything with this in about a year!! So, I'm going to copy the primary information, then close that issue as it is way out of date.

> Although at this point, I don't remember which was the last company I applied with.
> 
> As a reminder, I am using my OneNote note, "Working my way through the awesome-remote-job". Currently, that is in my "Personal (Web)" OneNote notebook.
