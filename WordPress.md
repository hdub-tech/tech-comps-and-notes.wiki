# WordPress

> [!NOTE]
> _This is just a collection of notes, particularly stemming from my work enhancing [trixsec/Brute-XMLRPC], which I gave a talk about at [DC512] in Oct 2026 (slides [HERE][hdub-tech-dc512-slides])._

# Table of Contents

* [Bookmarks](#bookmarks)
* [REST API](#rest-api)
    * [Listing Users](#listing-users)
        * [First admin always returns?](#first-admin-always-returns)
* [XML-RPC](#xml-rpc)
* [Tools](#tools)
    * [Containers](#containers)
    * [Attack tool comparisons](#attack-tool-comparisons)
        * [Brute-XMLRPC](#brute-xmlrpc)
        * [WPScan](#wpscan)
        * [Metasploit](#metasploit)
        * [WPXploit](#wpxploit)
* [For Defenders](#for-defenders)
* [Additional Resources](#addditional-resources)

# Bookmarks

My most referenced resources while working with WordPress.

- [WordPress REST API docs][wp-rest-api-docs]
- [WordPress XML-RPC docs][wp-xmlrpc] and the [old docs][wp-xmlrpc-old].
- [WordPress source code][wp-source-code]
- [WordPress release notes][wp-rn] - great place to get confirmation on when things happened in what versions. NOTE: sometimes the final release page does NOT list something added, but you can find it in an RC or beta release note. (Observed in 3.5 with [XML-RPC being enabled by default][wp-3.5-b1-rn]).
- [WordPress trac by milestone][wp-trac-milestone] - Also useful for `trac`king down when/where things were fixed.
- [WordPress forums][wp-forums]
- [WordPress CVEs][nist-wp]

# REST API

> [!IMPORTANT]
> Key takeaways:
>   - 4.4: [REST API added][wp-4.4-rn]
>   - 4.7: [`list_users` added to REST API][wp-4.7-rn] and _intentionally_ has an unauth version which lists users which have made public posts. _It appears the first admin user will be returned in this list regardless of if the public "Welcome to WordPress" post is made Private or Deleted!_
>   - [REST API docs][wp-rest-api-docs]
>     - [How-to find REST API][wp-discovery]

The [WordPress 4.4 Release Notes][wp-4.4-rn] mention the addition of the REST API Infrastructure.
<details><summary><i>Expand to see release note snippet</i></summary>
<br/><img width="500" height="470" alt="image" src="https://github.com/user-attachments/assets/da641fa2-2cc2-491f-9a47-13f5f3ca8252" />
</details>

## Listing Users
The [WordPress 4.7 Release Notes][wp-4.7-rn] mention the enhancement of the REST API to include getting user information.
<details><summary><i>Expand to see release note snippet</i></summary>
<br/><img width="500" height="470" alt="image" src="https://github.com/user-attachments/assets/4280ae65-d83c-4218-83b3-acea877cc6f9" />
</details>

You can see further confirmation of that in [the WordPress source code][wp-4.7-list-users]: 
<br/><img width="750" height="287" alt="image" src="https://github.com/user-attachments/assets/1afc8fef-fc99-4cb4-bc3d-bbcbe2ea8c08" /><br/><br/>

What isn't immediately obvious is that you can hit list_users without authenticating! By design! :shaking_face: It does NOT return ALL USERS when you aren't auth'ed though, just users that have a public post. [Source code here][wp-unauth-list-users] and [reddit discussion here][reddit-wp-unauth-list-users].
<details><summary><i>Expand to see snippets of both</i></summary>
<img width="925" height="90" alt="image" src="https://github.com/user-attachments/assets/dd6edac4-8557-45ee-98c1-848cc2156ac0" /><br/>
<img width="744" height="432" alt="image" src="https://github.com/user-attachments/assets/50fdc6ac-1350-48a1-8e2a-36ad3106b05d" /><br/><br/>
</details>

### First admin always returns?
When you first install WordPress, it creates a "Welcome to WordPress" **_PUBLIC_** blog entry authored by the first time set-up admin user. I **THOUGHT** this meant that if this blog post isn't deleted or changed to Private, then the first time set-up admin username will be returned by the `list_users` endpoint without authentication. But I tried both setting the initial blog entry to private AND deleting it, and the first time admin STILL comes back in those results. :shaking_face: :shaking_face: 
<details><summary><i>Expand to see images/videos</i></summary>
<br/><img width="1213" height="651" alt="image" src="https://github.com/user-attachments/assets/6e962f7f-9e8c-4b47-833a-c6592aef226a" /><br/><br/>
TODO - VIDEO
</details>

# XML-RPC

> [!IMPORTANT]
> Key Takeaways:
>   - 1.5.0: First - XML-RPC exists, `blogger.getUsersBlogs` exists
>   - 2.6.0: [`wp.getUsersBlogs` added][wp-getub-added] (NOT in 2.5.1 as the [trac ticket says][wp-trac-getUB])
>   - 3.5: XML-RPC is [enabled by default][wp-3.5-b1-rn]
>   - 4.4: XML-RPC [multicall updated][wp-4.4-nerf-xmlrpc] to stop further auth attempts after an invalid one was detected.

- [WordPress XML-RPC docs][wp-xmlrpc]
- Functional request body can be found in [my gist][hdub-tech-xmlrpc-request] (credit to pentest friend for supplying).

# Tools

## Containers

- [Official WordPress container][wp-container]
  - NOTE: WordPress switched docker image from mariadb to mysql with 6.4.2 version of WordPress container.
- [H Dub WordPress compose files][hdub-tech-wp-containers] (used for testing with the Brute-XMLRPC tool)
- [Docksal] / [Docksal WordPress][docksal-bp-wp] - Seems to be a fixed WordPress version. Was used for testing some of the Metasploit WordPress modules.

> [!WARNING]
> _If you run into an issue pulling the WordPress container about `there might not be enough IDs available in the namespace`, you might need to update the username in `/etc/sub[ug]id`. See this [RedHat rootless Podman article][redhat-rootless-podman] and [this issue in my vagrantfiles repo][hdub-tech-vagrantfiles18]._

## Attack tool comparisons

> [!NOTE]
> _Table built beginning of Sept 2026_

| Feature | Brute-XMLRPC | WPScan | Metasploit | Additional Notes |
| --- | --- | --- | --- | --- |
| **Version Detection** | Only whether 4.4+ :shrug: | Excellent :heavy_check_mark: | Excellent :heavy_check_mark: | In BruteXMLRPC's defense, it just wants to know if multicall is supported, and it detects enough to figure that out. |
| **Speed (multicall, 5 users, 20k passwords)** | 28 minutes :scream: | 12 seconds :heavy_check_mark: | 15 seconds :heavy_check_mark: | In Brute-XMLRPC's defense, it is doing random sized batches, with sleeps in between each batch to prevent memory and timeout issues. |
| **Speed (Brute Force, 5 users, 20k passwords, single thread)** | 115 minutes :scream: | 55 minutes BUT* :heavy_check_mark: | 65-83 minutes :shrug: | - *WPScan consistently ended progress at the 64190th check at 61.60% with Total Requests in the summary being 64360 - pretty sure the brute force crashed.<BR>- Metasploit has speed setting 0 (slowest) to 5 (fastest) |
| **Output successful user/pass** | Autowrites to `successful_logins.json` :heavy_check_mark: | Redirect stdout with `--output FILE` :shrug: | No creds db / output options :heavy_multiplication_x: | |
| **Skip/Warns with multicall on 4.4+** | :heavy_check_mark: | :heavy_multiplication_x: | :heavy_multiplication_x: | - BruteXMLRPC skips multicall prompt, offers brute force prompt<BR>- WPScan takes `--password-attack xmlrpc-multicall` literally, and it will still use large multicall requests and doesn't warn that it "won't work" even if it detects WordPress as an unsupported version<BR>- Metasploit warns, drops CHUNKSIZE to 1, and immediately spams |
| **Random Batch sizes** | multicall: 1300-1500<BR>brute force: 900-1100<BR>:heavy_check_mark: | fixed, user specified, default 500 :heavy_multiplication_x:  | fixed, user specified, default 1500 :heavy_multiplication_x: | |
| **Random sleeps** | 15-30 seconds :heavy_check_mark: | :heavy_multiplication_x: | :heavy_multiplication_x: | |
| **Asks before Brute forcing on 4.4+?** | :heavy_check_mark: | N/A | :heavy_multiplication_x: | WPScan runs batched multicall attack even if it "won't work". Metasploit recognizes batches won't work and automatically switches to a brute force attack with single calls. |
| **Outputs tallies** | multicall: match vs miss :heavy_check_mark:<br>brute force: totals only :shrug: | multicall: batch count only :heavy_multiplication_x:<BR>brute force: totals only :shrug: | :heavy_multiplication_x: | |
| **Enumerate user support?** | 4.4+ only using `wp/v2/users` :shrug: | All versions, with author id brute forcing :heavy_check_mark: | :heavy_multiplication_x: | |

### Brute-XMLRPC

[trixsec/Brute-XMLRPC] is a tool that can be used for brute force or multicall attacks against the WordPress XML-RPC feature. I found some issues with this tool, and a few things lacking, so I forked it to [hdub-tech/Brute-XMLRPC-fork], fixed/improved it, and PR'ed it back to the OG repo. I opened some issues in my fork which I plan to fix in the hopefully near future.

### WPScan

```bash
# For multicall, pre version 4.4
wpscan --url URL --usernames LIST_OR_FILENAME --passwords LIST_OR_FILENAME --password-attack xmlrpc-multicall
```

### Metasploit

1. Start `msfconsole`:

```bash
msfconsole
```

2. Load the `wordpress_multicall_creds` Auxiliary module and run with targeted values:

```bash
use auxiliary/scanner/http/wordpress_multicall_creds
# Don't add protocol to rhosts! (drop http/s)
run rhosts=$IP_OR_HOSTNAME rport=$PORT user_file=$FILENAME pass_file=$FILENAME
```

### WPXploit

[WPXploit] is referenced on the XML-RPC section of the [HackTricks wiki][hacktricks-wp]. It supports multi-threaded brute forcing of the XML-RPC API of WordPress **_without_** using the `wp.multicall` function.

# For Defenders

- [Enabling Two Step Authentication][wp-enable-2fa]
- [Key Brute Force Attack defenses][wp-brute-force-defense]: Strong and unique passwords, enable 2FA, passkeys, rate-limiting, captcha, protect or disable XML-RPC, keep WordPress and all its components u pto date, add edge/WAF protections.

# Additional Resources

- The [HackTricks wiki][hacktricks-wp] has a BUNCH of info about how to (ab)use WordPress.
- [Cloudflare write-up on Brute Force Amplification attack][cloudflare-wp-bf-attack]
- [Sucuri XML-RPC amplification attack and prevention blog post][sucuri-xmlrpc]
- [Kinsta blog post on XML-RPC][kinsta-xmlrpc], which is where I first saw the "_xml-rpc enabled by default since 3.5_" (and then confirmed it in the [WordPress 3.5 beta 1 Release Notes][wp-3.5-b1-rn])
- [Zscaler blog on malware exploiting Wordpress][zscaler-wp-malware] using pingback
- [Windshock Blog on WordPress vulnerabilities and mitigations][windshock-wp-vulns-mitigations]
- [Discussion][xmlrpc-multicall] about "adding" multicall to XML-RPC protocol.

<!-- Links -->
<!-- my stuff -->
[trixsec/Brute-XMLRPC]:        https://github.com/TrixSec/Brute-XMLRPC
[hdub-tech/Brute-XMLRPC-fork]: https://github.com/hdub-tech/Brute-XMLRPC-fork
[hdub-tech-bxr-readme]:        https://github.com/hdub-tech/Brute-XMLRPC-fork/blob/main/README.md
[hdub-tech-dc512-slides]:      https://github.com/hdub-tech/hdub-tech/blob/main/talks/meetups/dc512/2026-10/wordpress-xmlrpc-rabbithole.pdf
[hdub-tech-vagrantfiles18]:    https://github.com/hdub-tech/vagrantfiles/issues/18
[hdub-tech-wp-containers]:     https://github.com/hdub-tech/tech-comps-and-notes/tree/main/containers/wordpress
[hdub-tech-xmlrpc-request]:    https://gist.github.com/hdub-tech/c4d28ce321282de429f86df6bc1d554f
<!-- Official WordPress stuff -->
[wp-3.5-b1-rn]:           https://wordpress.org/news/2012/09/wordpress-3-5-beta-1/
[wp-4.4-rn]:              https://wordpress.org/news/2015/12/clifford/
[wp-4.4-nerf-xmlrpc]:     https://github.com/WordPress/wordpress-develop/commit/75ab50c
[wp-4.7-rn]:              https://wordpress.org/news/2016/12/vaughan/
[wp-4.7-list-users]:      https://github.com/WordPress/wordpress-develop/blob/4.7.0/src/wp-includes/rest-api/endpoints/class-wp-rest-users-controller.php#L190-L199
[wp-brute-force-defense]: https://developer.wordpress.org/advanced-administration/security/brute-force/#key-defenses
[wp-container]:           https://hub.docker.com/_/wordpress
[wp-discovery]:           https://developer.wordpress.org/rest-api/using-the-rest-api/discovery/#discovering-the-api
[wp-enable-2fa]:          https://developer.wordpress.org/advanced-administration/security/mfa/
[wp-forums]:              https://wordpress.com/forums/
[wp-getub-added]:         https://github.com/WordPress/wordpress-develop/blob/2.6.0/xmlrpc.php#L319-L323
[wp-rest-api-docs]:       https://developer.wordpress.org/rest-api/reference/
[wp-rn]:                  https://wordpress.org/news/category/releases/
[wp-rsd]:                 https://developer.wordpress.org/rest-api/using-the-rest-api/discovery/#rsd-really-simple-discovery
[wp-source-code]:         https://github.com/WordPress/wordpress-develop
[wp-trac-getub]:          https://core.trac.wordpress.org/ticket/7130
[wp-trac-milestone]:      https://core.trac.wordpress.org/query?milestone=2.5.1&resolution=fixed&status=closed&order=component&desc=1
[wp-unauth-list-users]:   https://github.com/WordPress/wordpress-develop/blob/7.0.4/src/wp-includes/rest-api/endpoints/class-wp-rest-users-controller.php#L321-L323
[wp-xmlrpc]:              https://developer.wordpress.org/apis/xml-rpc/
[wp-xmlrpc-old]:          https://codex.wordpress.org/XML-RPC_WordPress_API
[reddit-wp-unauth-list-users]: https://www.reddit.com/r/ProWordPress/comments/1clp2dm/comment/l2v1nu2/
<!-- Everything else -->
[cloudflare-wp-bf-attack]:        https://blog.cloudflare.com/a-look-at-the-new-wordpress-brute-force-amplification-attack/
[DC512]:                          https://www.meetup.com/dc512atx/
[docksal]:                        https://docksal.io
[docksal-bp-wp]:                  https://github.com/docksal/boilerplate-wordpress 
[hacktricks-wp]:                  https://hacktricks.wiki/en/network-services-pentesting/pentesting-web/wordpress.html
[sucuri-xmlrpc]:                  https://blog.sucuri.net/2015/10/brute-force-amplification-attacks-against-wordpress-xmlrpc.html#comment-6841
[kinsta-xmlrpc]:                  https://kinsta.com/blog/xmlrpc-php/
[nist-wp]:                        https://nvd.nist.gov/vuln/search#/nvd/home?cpeFilterMode=cpe&cpeName=cpe:2.3:a:wordpress:wordpress:-:*:*:*:*:*:*:*&resultType=records
[redhat-rootless-podman]:         https://www.redhat.com/en/blog/rootless-podman
[windshock-wp-vulns-mitigations]: https://windshock.github.io/en/post/2025-03-28-xml-rpc-security-vulnerabilities-analysis-and-mitigation-strategies/
[wpxploit]:                       https://github.com/VigneshSahoo/wpxploit
[xmlrpc-multicall]:               https://web.archive.org/web/20060624230303/http://www.xmlrpc.com/discuss/msgReader$1208?mode=topic
[zscaler-wp-malware]:             https://www.zscaler.com/blogs/security-research/malware-leveraging-xml-rpc-vulnerability-exploit-wordpress-sites