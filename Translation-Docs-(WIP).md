# Catalina Translation Investagation 

Catalina requires both English and Maori to be included in the UI languages 

## Arches Documentation 

- [Arches Translation Documentation](https://arches.readthedocs.io/en/stable/developing/advanced/localizing-arches/)
- [DJango Translation Documentation](https://docs.djangoproject.com/en/5.2/topics/i18n/translation/#localization-how-to-create-language-files)

## Localizing Arches

If you want to support localization in your Arches instance, first install [`gettext`](https://www.gnu.org/software/gettext/) on your system. This tool provides the basis for multilingual support.

```bash
apt update
apt upgrade
apt install gettext libgettextpo-dev
```

After installing `gettext`, follow these steps:

## 1. Update Your `settings.py`

Add this import statement at the top:

```python
from django.utils.translation import gettext_lazy as _
```

## 2. Update the `MIDDLEWARE` Setting

Copy the `MIDDLEWARE` setting to your project's `settings.py` file. If it's already there, ensure `"django.middleware.locale.LocaleMiddleware"` is uncommented:

```python
MIDDLEWARE = [
    # 'debug_toolbar.middleware.DebugToolbarMiddleware',
    "corsheaders.middleware.CorsMiddleware",
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    # 'arches.app.utils.middleware.TokenMiddleware',
    "django.middleware.locale.LocaleMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "arches.app.utils.middleware.ModifyAuthorizationHeader",
    "oauth2_provider.middleware.OAuth2TokenMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    # "django.middleware.clickjacking.XFrameOptionsMiddleware",
    "arches.app.utils.middleware.SetAnonymousUser",
]
```

## 3. Add Language Settings

Add the following to your `settings.py` file and update as needed:

```python
LANGUAGE_CODE = "en"
LANGUAGES = [
    ('de', _('German')),
    ('en', _('English')),
    ('en-gb', _('British English')),
    ('es', _('Spanish')),
]
SHOW_LANGUAGE_SWITCH = len(LANGUAGES) > 1
```

## 4. Update Your `urls.py`

Add this import at the top:

```python
from django.conf.urls.i18n import i18n_patterns
```

At the end of your `urls.py` file, add:

```python
if settings.SHOW_LANGUAGE_SWITCH is True:
    urlpatterns = i18n_patterns(*urlpatterns)
```

---

Once the system is prepared for localization, generate a Django message file (`.po` file) containing all translation strings.  
See [Localization: how to create language files](https://docs.djangoproject.com/en/stable/topics/i18n/translation/#localization-how-to-create-language-files) in the Django documentation.

Example commands for making and loading PO files can be found [here](https://github.com/archesproject/arches/blob/dev/7.0.x/arches/settings.py#L193).  
If loading a new PO file, replace the existing file and run `compilemessages`.

---

## Localizing Strings within Templates

Export strings from custom Arches templates for localization using Django admin commands (example uses French `"fr"`):

1. Create message files:

    ```bash
    django-admin makemessages -l fr
    ```

    If using a regionalized code (e.g., `fr-fr`), capitalize the region: `fr-FR`.

2. Compile message files:

    ```bash
    django-admin compilemessages
    ```

    Ignore errors like:  
    `Execution of msgfmt failed: $filename 'msgid' and 'msgstr' entries do not both begin with '\n'.`  
    Run the command again until it works.

---

## Localizing Strings within Graph Models

Generate PO files to localize graphs:

```bash
# Creates graph.po files for each language in LANGUAGES
python manage.py i18n makemessages
```

Edit the generated `.po` files as needed. Import them with:

```bash
python manage.py i18n loadmessages
```

This loads graph translation files for every language specified in `LANGUAGES`.

---

## Localizing the Arches Front End

After changing language settings, rebuild the front end:

```bash
rm -rf node_modules
rm -f package-lock.json
npm install
npm run build_development
python manage.py collectstatic --clear --noinput
```

---

## Setting up Localized Languages for Business Data

All languages in `LANGUAGES` are available for business data entry by default.  
To add more languages for business data only:

1. Go to the admin page: `http://localhost:8000/admin/`
2. Choose the "Languages" table: `http://localhost:8000/models/language`
3. Select "Add Language"
4. Fill in the information, including default direction.

Repeat for each new language. Remove unused languages as needed.  
Text widgets will now support the desired languages.

---

## RDF Imports and Exports

Business data can be exported in RDF format. Note: string directionality is lost, as RDF does not include directionality.  
See [active attempt](https://w3c.github.io/rdf-dir-literal/) to include direction in RDF.

---

## CSV Exports and Imports

You can import/export localized business data via CSV. Use the `--languages` switch to limit exported languages (all exported by default):

```bash
--languages en,es
```

If you re-import a limited subset, existing values for other languages will be overwritten in "overwrite" mode or added as a separate tile in "append" mode.  
There is currently no way to merge these values. If you plan to re-import, export all languages.

---

# What Does Weblate Do?

**Weblate** is an open-source web-based platform for collaborative translation of software projects. It helps teams and communities localize applications, websites, and documentation efficiently.

## Key Features

- **Translation Management:** Organizes translation strings and files for multiple languages.
- **Collaboration:** Allows multiple translators to work together, suggest, review, and approve translations.
- **Version Control Integration:** Syncs translations with Git, GitHub, GitLab, and other repositories.
- **Quality Checks:** Provides automatic checks for consistency, formatting, and completeness.
- **Web Interface:** Offers an easy-to-use web UI for translating and managing projects.

## Typical Use Case

Developers connect their project’s source code to Weblate, translators use the web interface to translate strings, and changes are automatically synced back to the code repository.

Learn more at [Weblate.org](https://weblate.org/).

## More Information/ other relavant Documentation

- [Weblate Docs](https://docs.weblate.org/en/latest/)