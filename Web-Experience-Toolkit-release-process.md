1. Go to the project root in your fork (e.g., myname/wet-boew) and pull the latest files (e.g., git pull upstream master)
2. Create a new branch (e.g., git checkout -b newrelease)
3. Update docs/versions/index-* with an entry for the new release and an updated date modified..
4. Update the wet-boew-build.version value in build\build-tasks.xml to buildversion (e.g., v3.1.6). In WET v4.0, instead update the version in bower.json and package.json (both in the root).
5. Commit the changes (e.g., git commit -m "Updated files for the v3.1.6 maintenance release")
6. Push the changes (e.g., git push origin newrelease)
7. Create a pull request then merge it in
8. Go to the project root of the main repository (wet-boew/wet-boew)
9. Pull the latest files (e.g., git pull origin master)
10. Tag the branch (e.g., git tag -a v3.1.6 -m "Source files for the v3.1.6 maintenance release.")
11. Push the tag (git push --tags)
12. Once wet-boew/wet-boew-dist has been updated with the previous pull request, go to the project root
13. Pull the latest changes (e.g., pull origin master-dist)
14. Tag the branch (e.g., git tag -a v3.1.6 -m "Production files for the v3.1.6 maintenance release.")
15. Push the tag (git push --tags)
16. Return to the project root of the main repository (wet-boew/wet-boew)
17. Update the wet-boew-build.version value in build\build-tasks.xml to nextbuildversion-development (e.g., v3.1.7-development). In WET v4.0, instead update the version in bower.json and package.json (both in the root).
18. Commit the changes (e.g., git commit -m "Updated the build version to v3.1.7-development")
19. Push the changes (e.g., git push origin master)
20. Build the release notes for the version in docs/versions/vX.X (e.g., docs/versions/v3.1). Highlight any important changes, especially any breaking changes.
21. Include the tag and link to the zip file for the source code and production files (part before the brackets is linked to the associated zip file):
```
Source code (Repository: wet-boew, Git tag: v3.1.6)
Production files (Repository: wet-boew-dist, Git tag: v3.1.6)
```
22. Include the number of commits per author between tags and add to the release notes (e.g., git shortlog -s -n v3.1.5..v3.1.6 > log.log)
23. Generate the list of commits between tags (e.g., git log v3.1.5..v3.1.6 "--pretty=format:&lt;li&gt;&lt;a href=\"https:&#47;&#47;github.com&#47;wet-boew&#47;wet-boew&#47;commit&#47;%h\"&gt;%s&lt;/a&gt; - %an, %ci&lt;/li&gt;" --reverse --no-merges > changelog.log > changelog.log)
24. Update the changelog for the branch (e.g., docs/versions/v3.1/v3.1-changelog-*.html) with the highlights for the new release, including breaking changes
25. Update the WET roadmap (docs/versions/rdmp-*) to reflect the release date and the target for the next release.
26. Update the tag for the release on the releases tab with an upload of the production files (**file name**: "v3.1.6-dist.zip", **link text:** "Production files (zip)") and the following links:
```
v3.1.6 release notes
v3.1 changelog
```
27. Update the downloads page (docs/versions/dwnld-*) with an entry for the new release.