## "Import Posts" Function Not Working

If the import posts function is not working, there are two common causes:

### 1. WordPress Configured with "Plain" Permalink Structure

#### Problem Description

After completing the initial setup of WP RAG, the "Import Posts" function may appear to start successfully, but no posts are actually imported. The import process runs as a background task, so **no error message is displayed to the user** even when the import fails.

**How to identify this issue:**
- You click the "Import Posts" button
- The background task starts without any error
- After waiting for a reasonable amount of time, the "Number of the posts imported to the WP RAG API" value remains at **0**
- This typically occurs when the WP RAG API server cannot access your WordPress site's REST API endpoints

#### Root Cause

This issue happens when WordPress is configured with the "Plain" permalink structure. When permalinks are set to "Plain", WordPress disables the `/wp-json/` REST API endpoints, causing them to return 404 errors. Since WP RAG relies on these REST API endpoints to import posts from your WordPress site during the background task execution, the import process silently fails without showing any error to the user.

See: [Wordpress JsonAPI - /wp-json/ was not found on this server - Stack Overflow](https://stackoverflow.com/questions/23842235/wordpress-jsonapi-wp-json-was-not-found-on-this-server#comment36703632_23842235)

#### How to Check Your Permalink Settings

1. Log in to your WordPress admin dashboard
2. Navigate to **Settings > Permalinks**
3. Check which permalink structure is currently selected

If "Plain" is selected, this is likely causing the import issue.

#### Solution

To resolve this issue, you need to change your permalink structure from "Plain" to any other available option:

1. Go to **Settings > Permalinks** in your WordPress admin dashboard
2. Select any permalink structure **except** "Plain". Recommended options include:
   - **Post name** (`/%postname%/`) - Most SEO-friendly option
   - **Day and name** (`/%year%/%monthnum%/%day%/%postname%/`)
   - **Month and name** (`/%year%/%monthnum%/%postname%/`)
   - **Numeric** (`/archives/%post_id%`)
   - **Custom Structure** - Define your own pattern

3. Click **Save Changes**
4. Return to WP RAG and retry the "Import Posts" function

#### Additional Notes

- Changing permalink structure is generally safe and won't affect your existing content
- If you have existing external links to your posts, consider setting up redirects
- The "Post name" structure is recommended for better SEO and user experience
- After changing permalinks, you may need to flush your caching plugin if you're using one

### 2. Access Blocked from WP RAG Server
#### Problem Description

The import posts function fails even though your WordPress site is configured correctly (not using "Plain" permalinks) and is accessible from your browser.

#### Root Cause

WP RAG's server is located in the AWS US East (N. Virginia) region, and the batch process attempts to access your WordPress site from this location to import posts. However, many hosting providers and WordPress security settings block access from overseas IP addresses by default.

This issue is particularly common with Japanese hosting providers (rental servers), which often have a setting to block all foreign IP addresses as a security measure.

#### How to Diagnose

* Check your WordPress site's access logs or security plugin logs for blocked requests from US IP addresses
* Look for firewall or security notifications from your hosting provider
* Test if your site is accessible from international locations using online tools

#### Solution

You need to disable the "block foreign IP addresses" setting in your hosting provider's control panel or security settings. The exact location of this setting varies by hosting provider, but it's typically found in:

* Hosting control panel security settings
* WordPress security plugin settings (e.g., Wordfence, iThemes Security, SiteGuard WP Plugin)
* WAF (Web Application Firewall) settings

If you cannot find this setting, contact your hosting provider's support team and ask them to allow access from overseas IP addresses.

### Future Improvements

We are aware of the limitations of the current implementation and are planning the following improvements:

1. **Enhanced Error Reporting**: Implement a way to check and display errors that occur during background task execution, so users can identify import failures more easily.

2. **Plain Permalink Compatibility**: Modify the system to work with "Plain" permalink structure, eliminating the need to change WordPress settings.
