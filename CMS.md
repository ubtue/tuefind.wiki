# CMS

**- Work in progress / not yet available on live servers -**

This page contains documentation for our new CMS functionality (still under development)

## Editing Pages

## Managing custom files

## Dynamic Content

Here are some examples for dynamic content and special syntax which is needed to render it. Note: The name of the commands originate from [VuFind's View Helpers](https://github.com/ubtue/tuefind/tree/master/module/VuFind/src/VuFind/View/Helper/Root) and local modifications.

**Note: So far this will not work in the editor preview, but you will see it when clicking the `Preview` button!**

| Use case  | Sample Syntax | Description |
| ------------- | ------------- | ------------- |
| Translated Display Texts (with proper escaping of special HTML characters) | `{{transEsc wiki_link}}` | Will be replaced by a translated display text from [VuFind](https://github.com/ubtue/tuefind/blob/master/languages/de.ini) or [our local additions](https://github.com/ubtue/tuefind/blob/master/local/tuefind/languages/de.ini). |
| Icons | `{{icon send-email}}` | Available icons can be found [here](https://ptah.ub.uni-tuebingen.de/devtools/icon). |
| Icons (colored) | `<span color="red">{{icon send-email}}</span>` | Same icon in different color (you can also use html color codes like `#FF0000`) |
| Generate URL to internal page | -TODO- | -TODO- |
| Images (from theme hierarchy) | `<img alt="Logo Uni Tübingen" src="{{imageLink Logo_Universitaet_Tuebingen.svg}}">` | Depends on your instance, but also all images from inherited themes are available, e.g. from [tuefind](https://github.com/ubtue/tuefind/tree/master/themes/tuefind/images), [tuefind2](https://github.com/ubtue/tuefind/tree/master/themes/tuefind2/images), [ixtheo2](https://github.com/ubtue/tuefind/tree/master/themes/ixtheo2/images) or [krimdok2](https://github.com/ubtue/tuefind/tree/master/themes/krimdok2/images). |
| Images (from custom files) | -TODO- | -TODO- |
| ... | ... | ... |

## Using git

Pages & Files can be synced via a [git repository](https://github.com/ubtue/tuefind_cms_sync), details will follow shortly.

