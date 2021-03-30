ShiraKamiSRS uses a repository system for users to discover new card sets to add. By default, every ShiraKamiSRS instance is loaded with a reference to the main public repository. Additionally, users can add third-party repositories to ShiraKamiSRS to gain access to more sets hosted within these repositories. 

## Hosting a repository

Anyone can host a custom set repository to share around. A repository in its most basic form is just a webserver that hosts some set export json files, with an index file for ShiraKamiSRS to read. 

### Hosting on GitHub: Repository Template

The easiest way to host your own repository, is by forking the [repository template](https://github.com/BeMacized/ShiraKamiSRS-Repository-Template) and hosting the files from GitHub using GitHub Pages. 

As a prerequisite, make sure you have a recent version of [NodeJS](https://nodejs.org/en/) (and npm) installed on your local machine.

#### Initial Setup

1. Start by forking the [repository template](https://github.com/BeMacized/ShiraKamiSRS-Repository-Template).
2. Clone it to your local machine with `git clone <git_url>`.
3. Export any sets you want your repository to host from ShiraKamiSRS

   <img src="https://user-images.githubusercontent.com/1163070/113060874-8b76f500-91b1-11eb-8337-4a135e10535a.png" width="350">

4. Place all your exported set json files into `repository/sets/`.
5. Run `npm install` in the root of the repository.
6. Run `npm run build` to generate the repository index file.
7. Make some changes in the now generated `repository/index.json` file.
    1. Change the `name` property to what you want your repository to be named when loaded within ShiraKamiSRS.
    2. (Optionally) fill the `imageUrl` property with the url for an image you would like to display as your repository icon within ShiraKamiSRS.
    3. (Optionally) fill the `homePageUrl` property with a url to the homepage of your set.
    4. (Optionally) fill the `description` property for each set.
8. Commit your changes and push them to the GitHub repository.
9. Go to your GitHub repository settings, scroll down and enable GitHub Pages for your repository on the root level.

   <img src="https://user-images.githubusercontent.com/1163070/113061298-1bb53a00-91b2-11eb-8e87-dbf4dc25a16e.png" width="350">

Your repository should now be available to use with any ShiraKamiSRS instance using the url:
```
https://<GITHUB_USERNAME>.github.io/<GITHUB_REPOSITORY_NAME>/repository/
```

#### Updating the repository

To update the repository:

1. Start by adding, removing, or changing any sets.
2. Run `npm run build` again in the root of your repository to update your existing repository index file. Old customizations will persist.
3. Optionally make your desired changes in `repository/index.json`.
3. Commit your changes and push them to the GitHub repository.

You're done! It can take a few minutes before ShiraKamiSRS instances stop caching the old index of your repository.
   

### Manually hosting a repository

