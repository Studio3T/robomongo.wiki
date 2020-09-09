
## Pre-Release

-   Create welcome tab image and content for new version  
-   Add previous version's config. file path into SettingsManager.cpp (for import from latest version feature)
    
-   Update release notes.  
    \robomongo\CHANGELOG
    
-   Update version number e.g. 1.1.0 → 1.2.0 (in \robomongo\CMakeLists.txt)  
    **Important**: Due to updates notification feature requirements "beta", "RC" or any other post string after version number must not be used, only three digit version number must be used e.g. "1.1.0".
-   Update main window title with user friendly version (e.g. Robomongo 1.0 instead of Robomongo 1.0.0)
-   Create and upload new image.png and contents.txt for WelcomeTab with 3T (Path e.g.: "[http://rm-feed.3t.io/](http://rm-feed.3t.io/)1.3.1/image.png").
-   Check/update About Dialog
-   git tag
-   Create new release on github: [https://github.com/Studio3T/robomongo/releases](https://github.com/Studio3T/robomongo/releases)
-   New blog post (**[https://robomongo.ghost.io/ghost/signin](https://robomongo.ghost.io/ghost/signin/))**
-   Update [README.md](http://README.md) ([https://github.com/paralect/robomongo](https://github.com/paralect/robomongo))
-   Update Wiki → Build docs

## Post-Release

-   Summary text for https://robomongo.org/download
-   Twitter announcement
-   Update github issues about new release fixes or features
-   Subscribe to new blog page to receive notification emails for comments (strangely, even the author of the blog needs to subscribe manually - login with Disqus and click subscribe)
-   Inform community (on github, stackoverflow, blogs, intercom etc..) about important feature releases (i.e. SSL, Replica Set etc..)
-   Send official release to Beta testers (optional)

