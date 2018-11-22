To enable a new language in the Open Cities Guide you have to do the following:

1. Add a YAML file in the `locales` folder in the root of the project. The YAML file is a set of keys and values for each string you need to localize in your site. The keys, which is how you will refer to these strings in your templates, must be the same in each locale, but the values will change. For instance, if you want to add support for the French language you can duplicate the `locales/en.yml` file and rename it as `locales/fr.yml` and then translate the string values.

2. Add a template in the `source/localizable` folder. You can duplicate the `source/localizable/index.en.html.md` file and rename it as `source/localizable/index.fr.html.md`. Then you can translate the `toc_footer` section and edit the includes section links to point to the posts in French (e.g. `- fr/posts/01-introduction`).

3. 

More information on how Open Cities Guide supports localization can be found in the [Middleman documentation](https://middlemanapp.com/advanced/localization/).