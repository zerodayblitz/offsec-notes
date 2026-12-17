# Information Gathering CTF 1

## Summary
An INE Skill Check lab (Assessment Methodologies: Information Gathering CTF 1) on active reconnaissance of a website. The task was to find five flags hidden on the target web server using the lab's listed tools: Firefox, `curl` and HTTrack.

**Result:** 5 of 5 flags captured. The lab tests how much you can learn about a website with a small toolset: fingerprinting the platform, finding unlinked content, mirroring a site, and searching what you collect.

## Scope and environment
- **Target:** `http://target.ine.local` (resolves only inside the lab)
- **Attacker:** browser-based Kali desktop in the INE lab, no internet
- **Tools:** Firefox, `curl`, `httrack`

## Flag clues

| Flag | Clue |
|---|---|
| 1 | This tells search engines what to and what not to avoid. |
| 2 | What website is running on the target, and what is its version? |
| 3 | Directory browsing might reveal where files are stored. |
| 4 | An overlooked backup file in the webroot can be problematic if it reveals sensitive configuration details. |
| 5 | Certain files may reveal something interesting when mirrored. |

## Flag 1: robots.txt
`/robots.txt` is a plain text file that asks well-behaved crawlers to skip certain paths. It isn't access control, since anyone can read it, and it often lists paths the owner would rather not have indexed. That makes it a standard first stop in recon.

I opened `target.ine.local/robots.txt` in Firefox. It listed `Disallow: /wp-admin/` and `Allow: /wp-admin/admin-ajax.php`.

## Flag 2: platform and version
I ran `curl -i http://target.ine.local` to read the response headers, hoping they would name the platform and version. That was a dead end for this flag. The `Server:` header showed **Apache**, which is the web server software, not the site built on top of it.

The platform declares itself in the page source instead. WordPress adds a `generator` meta tag naming itself and its version. I saved the response and searched it:

```
curl -i http://target.ine.local -o temp.txt
grep -i "generator" temp.txt
```

`-i` makes `grep` ignore case. The tag gave me the platform and version, which was the answer. I confirmed it against the HTTrack mirror of the site.

**Takeaway:** the web server shows up in the headers; the platform and version usually show up in the page source.

## Flag 3: directory listing
When a folder has no index file, Apache can list its contents ("Index of /..."). `/wp-includes/` returned a listing, but `/wp-content/` returned a blank page. A blank page means an index file exists, so there's no listing. It doesn't mean the folders inside are empty.

`wp-includes` and `wp-admin` are stock WordPress core, identical on every install, so they hold little of interest. `wp-content` holds the site-specific files (themes, plugins, uploads). I browsed into the subfolders of `wp-content`, and one of them returned a directory listing.

The listing contained a `.txt` file. I opened it in Firefox (clicking the filename in the listing), and the flag was inside. `curl` does the same from the shell:

```
curl http://target.ine.local/wp-content/<folder>/<file>.txt
```

HTTrack never found this because it only follows links, and nothing on the site linked to that folder.

## Flag 4: backup file
A `.php` file is executed by the server, so you see its output, not its source. A copy with a non-PHP ending is served as plain text, source included. This is **forced browsing**: guessing paths nothing links to and reading the status line (200 exists, 403 forbidden, 404 absent) and `Content-Length`.

I tried WordPress's main config file and common backup suffixes:

```
curl -i http://target.ine.local/wp-config.php        # 200, Content-Length: 0 (PHP executed, no output)
curl -i http://target.ine.local/wp-config<suffix>    # a 200 with a body means the source was served
```

Suffixes worth trying: `.bak`, `.old`, `~`, `.save`, `.swp`.

A copy with a non-PHP ending returned the config's source, which typically contains sensitive settings such as database credentials. The name `wp-config` came from my knowledge of WordPress's layout, not from the mirror.

## Flag 5: mirroring
I mirrored the whole site and searched it:

```
httrack target.ine.local -O "/root/websites/CTF" -%v
grep -irE "fl(a|@)g" CTF
```

A file in the mirror matched. HTTrack saves what the server returns, not the PHP source, and it adds a hash suffix to filenames that collide or carry query strings.

Why the pattern is written that way:
- `-i` ignores case, because the flag may be `FLAG` or `flag`.
- `-r` searches the whole mirror folder.
- `-E` enables alternation, so `(a|@)` matches either `a` or `@`, because the flag format uses both `FLAG` and `FL@G`.

## HTTrack runs

| Run | Command target | Result |
|---|---|---|
| `CTF` | whole site | Useful full mirror, with the homepage |
| `CTF2` | `/wp-includes/` | Stock core files, little value |
| `CTF3` | `/wp-content/` | Nearly empty (blank page) |

## Takeaways
- The web server and the platform are different layers, and they show up in different places.
- A mirror only contains what's linked.
- A directory listing exists only when there's no index file.
- A non-PHP copy of a PHP file is served as text.
