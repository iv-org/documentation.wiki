When a new instance request is submitted, follow these steps to ensure the instance meets the requirements.

Feel free to edit this page if you have additional steps to suggest.

> [!TIP]
> To get notifications for every new issue or comment in the repository, enable "watch repository" on GitHub:
>
> <img src="https://github.com/iv-org/documentation/assets/139829103/5ee11924-0661-4689-9d11-f6ee1c77388f" width="200">

## Initial checks

### 1. Source code modifications

- Examine the source code of the instance on key pages like the channel page, home page, and popular page.
- Check for any modifications compared to a vanilla instance.
- If modifications are found and the instance does not provide a source code URL, request the modifications to be published.

### 2. Check for trackers or suspicious scripts

- Review the page source code for tracking scripts or suspicious scripts. If you find any, request that the instance owner remove them.
- Scripts that appear strange or potentially malicious are not permitted. Common examples you may encounter are [Cloudflare Web Analytics](https://developers.cloudflare.com/analytics/web-analytics/) or [Cloudflare JavaScript detections](https://developers.cloudflare.com/bots/reference/javascript-detections). However, there is also the possibility of more nefarious scripts like cryptominers or information stealers.
- To help with identifying trackers and scripts, use the network tab in your web browser's developer tools or browser extensions like [uBlock Origin](https://github.com/gorhill/uBlock) or uMatrix. These tools can help reveal what scripts are loading and where they originate from.

### 3. Post-install configuration

- Verify that the instance has completed all the steps in the post-install configuration as outlined in the [documentation](https://docs.invidious.io/installation/#post-install-configuration), including settings like `https_only`, `domain`, etc.
- Request the RSS feed of a channel ([example on the yewtu.be instance](https://yewtu.be/feed/channel/UCuAXFkgsw1L7xaCfnd5JJOw)). If `https://theinstancedomain.com` appears after `<media:thumbnail url="`, the configuration is correct.

### 4. Instance updates

- Ensure the instance is up-to-date, preferably no more than 2 weeks old.
- If not, request the instance to be updated and emphasize the importance of keeping it current.

### 5. CDN usage

- Check if the instance is behind a CDN like Cloudflare. If so, verify that it is mentioned in the "Man in the Middle" section.

### 6. Tutorial completion

- Confirm that the instance administrator has followed the two tutorials: [IPv6 rotator](https://docs.invidious.io/ipv6-rotator/) and [Improving instance performance](https://docs.invidious.io/improve-public-instance/). The IPv6 rotator is mandatory.

Use GitHub labels like "passed-checks", "passed-uptime", or "failed-checks" to assist maintainers in tracking the status of each instance.

## After 30 days

### 1. Review uptime

Review the Uptime Robot link to assess the instance's uptime over the last 30 days.

### 2. Repeat initial checks

If the uptime is satisfactory, repeat the initial checks outlined above.

### 3. Final approval

If the instance passes all checks, add it to the end of the list in the [instances.md](https://github.com/iv-org/documentation/blob/master/docs/instances.md) file. Mention Cloudflare usage if applicable.

### 4. Close the issue

Close the issue.
