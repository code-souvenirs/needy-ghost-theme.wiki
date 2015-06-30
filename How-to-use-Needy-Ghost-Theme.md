#### Site Google Authorship

Link your Google plus profile link to enable Google Authorship

This can be done by updating `link` tag in `default.hbs` file

```
<link rel="author" href="https://plus.google.com/+YourProfile"/>
```

#### Site Keywords

Add keywords that relates your site content in `default.hbs`:

```
<!-- Page keywords -->
<meta name="keywords" content="your,keywords,go,here" />
```

#### robots.txt file - Sitemap reference

Add reference to your automated ghost build sitemap URL in `robots.txt` file:
```
Sitemap: http://<your-blog-domain-here>/sitemap.xml
```

#### Side wide - After content block

This placeholder is located in `default.hbs` file. You can use this block to add any content / code side wide after the content (blog post listing / post content). Can be used to serve ADS in this section.

Locate following HTML comment to fill this block:
```
<!-- EMPTY BLOCK TO ADD SOMETHING AFTER MAIN CONTENT ON ALL PAGES - BEGINS -->
**Place your content or ad block snippet here**
<!-- EMPTY BLOCK TO ADD SOMETHING AFTER MAIN CONTENT ON ALL PAGES - ENDS -->
```

#### Social sharing button / code block:

Located in `post.hbs`. Use this placeholder to add code / snippet that shows share buttons. You can use AddThis or other popular social sharing buttons kits to do so.

This placeholder can be found by locating following HTML comment:
```
<!-- SOCIAL SHARING SECTION BEGINS -->
**Place your social sharing and / or 'AddThis' snippet here**
<!-- SOCIAL SHARING SECTION ENDS -->
```

#### Article / post comments:

You can integrate DISQUS comment system into your blog by using this place holder. It can be located in `post.hbs` file finding following HTML comment
```
<!-- DISQUS OR OTHER COMMENT SECTION BEGINS -->
**Place your disqus / other comment snippet here**
<!-- DISQUS OR OTHER COMMENT SECTION ENDS -->
```

#### Remove sidebar and extend main content to full width:

You might not need or want right sidebar. I have seen few blogs using this theme who removed it.  This is how you can do it:

* Remove following code snippet from `default.hbs` file:
```
{{! Needy Ghost Theme: Partials - Site wide sidebar (not visible in mobile devices) }}
{{> sidebar}}
```
* Change 'l9' to 'l12' in `default.hbs` file for tag just below following HTML comment:
```
<!-- Needy Ghost Theme: Change 'l9' to 'l12' if sidebar is removed and you want full width main content -->
```

#### Link to your other accounts:

Use social icons to link your other site profile / account. Update URL with your site URL in `partials/footer.hbs` by searching for following HTML comment:
```
<!-- SOCIAL LINKS SECTION - BEGINS -->
<!-- SOCIAL LINKS SECTION - ENDS -->
```

#### Ghost / Hosting / Theme credit:

Update ghost / hosting / theme credit note by finding following HTML comment in `partials/footer.hbs` file:
```
<!-- FOOTER - GHOST, HOSTING AND THEME CREDITS -->
```

Request to keep back-link to theme's github URL or Authors blog in credits, appreciate it.

#### Content copyright notice:

Update copyright notice for content of your blog by finding following HTML comment in `partials/footer.hbs` file:
```
<!-- FOOTER - COPYRIGHT NOTE -->
```

#### Site wide disclaimer:

Update disclaimer note by updating `partials/disclaimer.hbs` file:
```
<!-- FOOTER - COPYRIGHT NOTE -->
```

To remove disclaimer note entirely, remove following section from `partials/footer.hbs` file:
```
<!-- DISCLAIMER HOOKUP - BEGINS -->
<div class="row">
  <div class="col l12 m12 s12">
    <div class="center-align">
      {{> disclaimer}}
    </div>
  </div>
</div>
<!-- DISCLAIMER HOOKUP - ENDS -->
```

#### Change site wide theme color?

Not a fan of current theme color palette used?
You can change that to your choice by editing `assets/css/theme.less` file. 

Used color definitions can be found in `Color palette` section.
Note: The blog theme utilizes `theme.min.css` so once you have updated the `theme.less` - use less compiler to generate `theme.css` and minify to obtain `theme.min.css` and replace the existing one with the updated to see the change.

If that is kind of pain in ass then refer [developer notes](https://github.com/jsinh/needy-ghost-theme#development-notes) on themes repository home page to use Atom and packages to automate above.

Author haven't tested it himself so you are on your own on this one. Best of luck !!

#### Facing any troubles using theme or integrating?

Raise a issue here - [Needy ghost theme issues](https://github.com/jsinh/needy-ghost-theme/issues) (preferable) or contact via email - {jachauhan}{at}{gmail}{dotcom}