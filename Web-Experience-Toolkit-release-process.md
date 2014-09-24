## v4.0 ##

1. Go to the project root in your fork (e.g., myname/wet-boew) and pull the latest files (e.g., git pull upstream master)
2. Create a new branch (e.g., git checkout -b newrelease)
3. Update site/pages/docs/versions/index-* with the new release information.
4. Update the WET roadmap (site/pages/docs/versions/rdmp-*) to reflect the release date and the target for the next release.
5. Update the downloads page (site/pages/docs/docs/versions/dwnld-*) with an entry for the new release, including each of the additional themes.
6. Update "version" in bower.json and package.json (remove "-development").
7. Build the release notes for the version in docs/versions/vX.X (e.g., docs/versions/v4.0). Highlight any important changes, especially any breaking changes. Use a previous version as a template to speed up the process.
 1. Include the release date and link to the associated anchor on the download page.
 2. Include the number of commits per author since the last tag and add to the release notes (e.g., git shortlog -s -n --no-merges v4.0.4.. > log.log)
 3. Generate the list of commits since the last tag (e.g., git log v4.0.4.. "--pretty=format:&lt;li&gt;&lt;a href=\"https:&#47;&#47;github.com&#47;wet-boew&#47;wet-boew&#47;commit&#47;%h\"&gt;%s&lt;/a&gt; - %an, %ci&lt;/li&gt;" --reverse --no-merges > changelog.log)
8. Update the changelog for the branch (e.g., docs/versions/v4.0/v4.0-changelog-*.html) with the highlights for the new release, including breaking changes
9. Commit the changes (e.g., git commit -m "Updated files for the v4.0.5 maintenance release")
10. Push the changes (e.g., git push origin newrelease)
11. Create a pull request then merge it in
12. Go to the project root of the main repository (wet-boew/wet-boew)
13. Pull the latest files (e.g., git pull origin master)
14. Tag the branch (e.g., git tag -a v4.0.5 -m "Source files for the v4.0.5 maintenance release.")
15. Push the tag (git push --tags)
16. Once the v4.0-dist branch of wet-boew/wet-boew-dist has been updated with the previous pull request, go to the project root and checkout the v4.0-dist branch (e.g., git checkout v4.0-dist)
17. Pull the latest changes (e.g., pull origin v4.0-dist)
18. Tag the branch (e.g., git tag -a v4.0.5 -m "Production files for the v4.0.5 maintenance release.")
19. Push the tag (git push --tags)
20. Return to the project root of the main repository (wet-boew/wet-boew)
21. Update "version" in bower.json and package.json (increment version number and append "-development")
22. Commit the changes (e.g., git commit -m "Updated the build version to v4.0.6-development")
23. Push the changes (e.g., git push origin master)
24. Update the tag for the release on the releases tab with an upload of the production files and the following links:
 * v4.0.5 release notes
 * v4.0 changelog
25. Do the following steps for each additional theme (e.g., Base theme):
 1. Go to the project root in your fork for the theme (e.g., myname/theme-base) and pull the latest files (e.g., git pull upstream master)
 2. Create a new branch (e.g., git checkout -b newrelease)
 3. Update "version" in bower.json and package.json (remove "-development"). Also update "devDependencies" - "wet-boew" to the latest tag on wet-boew/wet-boew (e.g., "git://github.com/wet-boew/wet-boew.git#v4.0.5")
 4. Commit the changes (e.g., git commit -m "Updated files for the v4.0.5 maintenance release")
 5. Push the changes (e.g., git push origin newrelease)
 6. Create a pull request then merge it in
 7. Go to the project root of the main theme repository (e.g., wet-boew/theme-base)
 8. Pull the latest files (e.g., git pull origin master)
 9. Tag the branch (e.g., git tag -a v4.0.5 -m "Source files for the v4.0.5 maintenance release.")
 10. Push the tag (git push --tags)
 11. Once the theme's branch on wet-boew/themes-dist has been updated with the previous pull request, go to the project root wet-boew/themes-dist
 12. Checkout the theme's branch (e.g., git checkout theme-base)
 13. Pull the latest changes (e.g., pull origin theme-base)
 14. Tag the branch (e.g., git tag -a v4.0.5-theme-base -m "Production files for the v4.0.5 maintenance release of the Base theme.")
 15. Push the tag (git push --tags)
 16. Return to the project root of the main theme repository (e.g., wet-boew/theme-base)
 17. Update "version" in bower.json and package.json (increment version number and append "-development"). Also update "devDependencies" - "wet-boew" to "https://github.com/wet-boew/wet-boew.git#master"
 18. Commit the changes (e.g., git commit -m "Updated the build version to v4.0.6-development")
 19. Push the changes (e.g., git push origin master)
 20. Update the tag for the release on the releases tab with an upload of the production files and the following links:
   * v4.0.5 release notes
    * v4.0 changelog
26. Do the following for the generator-wet-boew-theme repository:
 1. Go to the project root in your fork for the generator-wet-boew-theme (e.g., myname/generator-wet-boew-theme) and pull the latest files (e.g., git pull upstream master)
 2. Create a new branch (e.g., git checkout -b newrelease)
 3. Update "version" in package.json
 4. Commit the changes (e.g., git commit -m "Updated files for the v4.0.5 maintenance release")
 5. Push the changes (e.g., git push origin newrelease)
 6. Create a pull request then merge it in
 7. Go to the project root of the main theme repository (e.g., wet-boew/generator-wet-boew-theme)
 8. Pull the latest files (e.g., git pull origin master)
 9. Tag the branch (e.g., git tag -a v4.0.5 -m "v4.0.5 maintenance release.")
 10. Push the tag (git push --tags)

## v3.1.x ##

1. Go to the project root in your fork (e.g., myname/wet-boew-v31/wet-boew) and pull the latest files (e.g., git pull upstream master)
2. Create a new branch (e.g., git checkout -b newrelease)
3. Update index-* in docs/versions/ with the new release information.
4. Update the WET roadmap (site/pages/docs/versions/rdmp-*) to reflect the release date and the target for the next release.
5. Update the downloads page (site/pages/docs/docs/versions/dwnld-*) with an entry for the new release.
6. Update the wet-boew-build.version value in build\build-tasks.xml (remove "-development").
7. Build the release notes for the version in docs/versions/v3.1. Highlight any important changes, especially any breaking changes. Use a previous version as a template to speed up the process.
 1. Include the release date and link to the associated anchor on the download page.
 2. Include the number of commits per author since the last tag and add to the release notes (e.g., git shortlog -s -n --no-merges v3.1.13.. > log.log)
 3. Generate the list of commits since the last tag (e.g., git log v3.1.13.. "--pretty=format:&lt;li&gt;&lt;a href=\"https:&#47;&#47;github.com&#47;wet-boew&#47;wet-boew&#47;commit&#47;%h\"&gt;%s&lt;/a&gt; - %an, %ci&lt;/li&gt;" --reverse --no-merges > changelog.log)
8. Update the changelog for the branch (e.g., docs/versions/v3.1/v3.1-changelog-*.html) with the highlights for the new release, including breaking changes
9. Commit the changes (e.g., git commit -m "Updated files for the v3.1.13 maintenance release")
10. Push the changes (e.g., git push origin newrelease)
11. Create a pull request then merge it in
12. Go to the project root of the main repository (wet-boew/wet-boew-v31/wet-boew)
13. Pull the latest files (e.g., git pull origin v3.1)
14. Tag the branch (e.g., git tag -a v3.1.13 -m "Source files for the v3.1.13 maintenance release.")
15. Push the tag (git push --tags)
16. Once the v3.1-dist branch of wet-boew/wet-boew-dist has been updated with the previous pull request, go to the project root and checkout the v3.1-dist branch (e.g., git checkout v3.1-dist)
17. Pull the latest changes (e.g., pull origin v3.1-dist)
18. Tag the branch (e.g., git tag -a v3.1.13 -m "Production files for the v3.1.13 maintenance release.")
19. Push the tag (git push --tags)
20. Return to the project root of the main repository (wet-boew/wet-boew-v31/wet-boew)
21. Update the wet-boew-build.version value in build\build-tasks.xml (increment version number and append "-development").to nextbuildversion-development (e.g., v3.1.7-development)
22. Commit the changes (e.g., git commit -m "Updated the build version to v3.1.14-development")
23. Push the changes (e.g., git push origin v3.1)
24. Update the tag for the release on the releases tab with an upload of the production files and the following links:
 * v3.1.13 release notes
 * v3.1 changelog