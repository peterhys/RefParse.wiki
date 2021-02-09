User can extend the capabilities of RefParse by adding customized templates. RefParse template is written in Cheetah3 template format. To start a configuration template, run `refparse config`. The user template file, located in `~/.refparse/user_config.ymal` is created with brief instruction in comments. The default editor is `vim`, depend on the platform, other text editor can be used. For example to run in `nano`: run `refparse config nano`.

The yaml file should be written in key/value pair format (hash/dictionary). The key is processed as the name of the format, and value is processed as the Cheetah3 template.

For example:
```
Template1: |
	$title
Template2: |
	$url
	$title
```
represents two formats, Template1 and Template2, with first template only showing the title of the article, and second showing the url and title of the article in separate lines. RefParse does not check the validity of the Cheetah3 template, please proceed with caution.

RefParse supports selected filters. Access the filters in template, use `$FN.` The available filters are (as of version 0.1.1):
- Python standard: `list` and `map` - `$FN.list()` and `$FN.map()`
- Change string to [titlecase](https://github.com/ppannuto/python-titlecase): `titlecase.titlecase` function - `$FN.titlecase()`
- Convert unicode to latex [pylatexenc](https://github.com/phfaist/pylatexenc): `pylatexenc.latexencode.unicode_to_latex` function - `$FN.unicode_to_latex()`
- Get month name/abbreviation from month string (’0’ - ‘12' or empty): modified `calendar.month_name` and `calendar.month_abbr` - `$FN.month_name()` and `$FN.month_abbr()`


[[RefParse API|API]]   
[Yaml documentation](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html)   
[Cheetah3 documentation](https://cheetahtemplate.org/users_guide/index.html)