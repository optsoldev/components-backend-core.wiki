Feel free do contribute to our SDK. How do we work?

We are following git flow. 

feature: new implementations

release: tags and releases

hotfix: critical bug that can't wait for new releases.

in your terminal do

``git checkout develop && git fetch``

``git checkout -b feature/new-feature``

After you change and made your commits type to squash your commits and get changes made in develop before your push. 

``git merge origin/develop && git reset --soft origin/develop``

``git push origin feature/new-feature``

Now you can do a pull request to our develop branch. If everything is alright your changes are going to be merged. (remember that every pull request has to be matched with an ISSUE)

If we are ready to create a new release in our terminal.

``git checkout develop && git fetch && git checkout -b release/v1.0.0 && git push origin release/v1.0.0``

Ps.: Remember to change the version of the release for the new version.

``git tag -a v1.0.0 -m "Release objective"``

``git show v1.0.0 && git push origin v1.0.0``

now we do a pull request of the release/v1.0.0 to our main.


Ps.: If you found a bug. you merge into release branch and then do a pull request to main and develop. 