**- Work in progress / not yet available on live servers -**

This page contains documentation for our new CMS functionality (still under development)

## First Steps / Getting Started

To access the CMS backend functionality, you must be logged-in with a user which has been granted either `admin` or `cms`-specific rights. 

<img width="670" height="68" alt="grafik" src="https://github.com/user-attachments/assets/6be9ac69-5074-4ba2-a51e-6a0ea337c3f5" />

When Navigating to the `My Account` section, you will see additional CMS-related menu entries in the "Admin"-Section. (Adding rights for user accounts can only be done by the development team so far).

<img width="346" height="384" alt="grafik" src="https://github.com/user-attachments/assets/17c1f3c1-15b0-4068-8b2d-750419774aaf" />

- `CMS Pages`: Overview (check existing pages, navigate to other actions like edit, etc.)
- `CMS Pages History`: Check history for all pages (who edited which page at which point, ...)
- `CMS Pages Docs`: Upload custom documents (images, PDF files, ...) => see `Managing custom files` section below for more information.

## Creating / Editing Pages

Adding new pages can only be done by the development team so far. Typically new pages will be migrated to the CMS from existing old-style file-based pages, where we need to check whether e.g. all dynamic content-related features are already covered by the CMS functionality.

To edit a page and its translations, navigate to `CMS Pages`, and click on the `Edit` action in the `Actions` column.

The `Page System Name` is the name of the page under which it can be accessed later (e.g. `/Content/<page_system_name>`). It can also be used to reference the page from other pages, see the `content-page` example below.

<img width="474" height="88" alt="grafik" src="https://github.com/user-attachments/assets/02b9db77-e605-4bb4-ac2d-3f98dd55ee98" />

Next you will see a couple of tabs that reflect all languages available in your current instance (e.g. ixtheo will be available in more languages than relbib).

<img width="503" height="64" alt="grafik" src="https://github.com/user-attachments/assets/b5ab58a5-c71f-46bc-9895-67389f955289" />

Below that, you can set a Title which will be shown as a headline for the page in the selected language. Make sure to never leave this empty, since this will lead to this whole translation of the page in this language being deleted on save.

<img width="437" height="79" alt="grafik" src="https://github.com/user-attachments/assets/b5e24b77-4147-46ac-a189-92ca78a63e84" />

Below that in the `Content` section, there is a WYSIWYG-Editor which can be used for editing either a preview of the page (default).

<img width="668" height="129" alt="grafik" src="https://github.com/user-attachments/assets/5aa467cf-c7ce-4f4e-afbe-ccccf4c6ac38" />

Alternatively, you can switch to the `Code View` by using the according button (currently 2nd from the right end).

<img width="774" height="109" alt="grafik" src="https://github.com/user-attachments/assets/ba0a7b00-80c8-4482-a37d-90fed90efd44" />

There are a couple of Placeholders being available, which are not part of the HTML Standard specification (especially everything that looks like `{{...}}`. This might not be previewed correctly inside the WYSIWYG editor, but you can use the `Preview` Button at the bottom to show a popup and fully try to render the page within the VuFind context. There, you can also use the `Update` button to save your changes.

<img width="158" height="46" alt="grafik" src="https://github.com/user-attachments/assets/e1e7f330-50dc-48a7-9488-9ecc33a55fb2" />

In this example, only the placeholder will be shown in the WYSIWYG Editor Preview, but it will be resolved in the Preview popup window:

<img width="457" height="222" alt="grafik" src="https://github.com/user-attachments/assets/bd055cc5-9eae-421f-838a-c7e8bfcb2635" />

Of course, you can also "simply" write text and use the buttons for some simple text formatting (bold, italic, colors, etc.). But for more complex scenarios you might want to edit HTML directly. The next section will go more into detail about certain special cases and howto generate dynamic content.

## Dynamic Content

Here are some examples for dynamic content and special syntax which is needed to render it. Note: The name of the commands originate from [VuFind's View Helpers](https://github.com/ubtue/tuefind/tree/master/module/VuFind/src/VuFind/View/Helper/Root) and local modifications.

**Note: So far this will not work in the WYSIWYG-editor's own preview mode, but you will see it when clicking the `Preview` button below!**

| Use case  | Sample Syntax | Description |
| ------------- | ------------- | ------------- |
| Translated Display Texts (with proper escaping of special HTML characters) | `{{transEsc wiki_link}}` | Will be replaced by a translated display text from [VuFind](https://github.com/ubtue/tuefind/blob/master/languages/de.ini) or [our local additions](https://github.com/ubtue/tuefind/blob/master/local/tuefind/languages/de.ini). |
| Icons | `{{icon send-email}}` | Available icons can be found [here](https://ptah.ub.uni-tuebingen.de/devtools/icon). |
| Icons (colored) | `<font color="red">{{icon send-email}}</font>` | Same icon in different color (you can also use html color codes like `#FF0000`) |
| Link to internal page | `<a href="{{url search-home}}">Link zur Starseite</a>` | Simple link to other page |
| Link to internal page (with parameters) | `<a href="{{url content-page [page=>A_Z]}}">A-Z</a>` | Link to content page. The CMS database will be checked first. If there is no page available in the CMS database with the given ID, the page will be searched for within the theme hierarchy (see separate section).  |
| Link to record | -TODO- | Link to another record (don't forget to add information whether it's a biblio or authority record!) |
| Images (from theme hierarchy) | `<img alt="Logo Uni Tübingen" src="{{imageLink Logo_Universitaet_Tuebingen.svg}}">` | Depends on your instance, but also all images from inherited themes are available. See "Theme Hierarchy" section for more information. |
| Images (from custom files) | -TODO- | -TODO- |
| ... | ... | ... |

## Theme Hierarchy

At some points you might want to use re-images, files, etc. from other themes, which will be inherited.

E.g. if you edit a page for relbib (which uses the relbib2 theme), and you need a proper URL for the Uni Tübingen logo (e.g. to be used to load an image), you can specify `{{imageLink Logo_Universitaet_Tuebingen.svg}}` as in the example above. The code will then look for a proper file in the `themes/relbib2/images` directory. If it cannot find one, it will try to find it in ixtheo2, then in tuefind2, and finally in tuefind, where it is actually located (so there is no need to upload the same file multiple times in every instance). These common files will be managed via the development team.

Here's an overview over the current theme hierarchy:

- [root](https://github.com/ubtue/tuefind/tree/master/themes/root)
  - [bootstrap5](https://github.com/ubtue/tuefind/tree/master/themes/bootstrap5)
    - [tuefind](https://github.com/ubtue/tuefind/tree/master/themes/tuefind)
      - [ixtheo](https://github.com/ubtue/tuefind/tree/master/themes/ixtheo) (deprecated, remaining files will be moved to ixtheo2 as soon as bibstudies/churchlaw refactoring is complete)
        - [bibstudies](https://github.com/ubtue/tuefind/tree/master/themes/bibstudies) (will be moved to ixtheo2 soon)
        - [churchlaw](https://github.com/ubtue/tuefind/tree/master/themes/churchlaw) (will be moved to ixtheo2 soon)
      - [tuefind2](https://github.com/ubtue/tuefind/tree/master/themes/tuefind2)
        - [ixtheo2](https://github.com/ubtue/tuefind/tree/master/themes/ixtheo2)
          - augustine (coming soon)
          - [relbib2](https://github.com/ubtue/tuefind/tree/master/themes/relbib2)
        - [krimdok2](https://github.com/ubtue/tuefind/tree/master/themes/krimdok2)

## Managing custom files

You can also upload custom files yourself which are specific for your own instance, but this should be done only if your file will not be re-used by other instances (e.g. a specific partner logo that will only be shown in IxTheo, but not in RelBib).

Therefore, please go to the "CMS Pages Docs" section in the menu. (More details follow soon).

## Using git

Pages & Files can be synced via a [git repository](https://github.com/ubtue/tuefind_cms_sync), details will follow shortly.

## Migration to newer VuFind versions

The commands specified above are depending on VuFind standard View Helpers. If they will be changed or re-named in future VuFind versions, we will try to migrate them automatically while patching the servers (we will prepare proper migration routines). This means that the git sync might be disabled during test phase (if e.g. test servers have different version than the live server) to make sure that the live system will still be able to display its current state until the rollout on all servers is complete