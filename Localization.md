To enable a new language in the Open Cities Guide you have to do the following:

1. Translate the YAML file in Transifex and download it (e.g. `fr.yml`).
2. Add the YAML file in the `locales` folder in the root of the project (e.g. `locales/fr.yml`)
3. Add a template in the `source/localizable` folder. You can duplicate the `source/localizable/index.en.html.md` file and rename it as `source/localizable/index.fr.html.md`. Then you can translate the `toc_footers` section and edit the includes section links to point to the posts in French (e.g. `- fr/posts/01-introduction`). Please note that the YAML files localize the template only. The website content is included in posts so by localizing the post links you define which folder must be used for the desired language.
4. Create a folder `includes/fr` and then add the posts files you translated in Transifex.

More information on how Open Cities Guide supports localization can be found in the [Middleman documentation](https://middlemanapp.com/advanced/localization/).