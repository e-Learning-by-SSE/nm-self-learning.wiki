
## Package and Project Management

### NPM Packages and Updates

### Nx migrations

### Adding a Library

## Coding

### API Routes

### Adding Translations / Locales

#### Translation content

By default, `next-i18next` expects your translations to be organised as such:

```
.
└── apps
    └── site
        └── public
            └── locales
        	├── en
        	|   └── nameSpace.json
                └── de
            	    └── nameSpace.json
```

Each JSON file represents a namespace and contains key-value pairs that map translation keys to their corresponding strings. For example:

```JSON
{
	"key1": "Tranlation1",
	"key2": "Tranlation2",
	"key3": "Translation3"
}
```
 
To translate a particular word or sentence, ensure that the relevant key exists in all applicable language files.

#### Performing In-Code Translations

##### Server Site

To provide translations on pages using server-side rendering, import and return translations via the `getServerSideProps` function:

```TypeScript
import { serverSideTranslations } from "next-i18next/serverSideTranslations";


export async function getServerSideProps({ locale }: { locale: string }) {
	return {
		props: {
			...(await serverSideTranslations(locale, ["nameSpace1", "nameSpace2"]))
		}
	};
}
```

Each namespace in use must be included in the array. The locale parameter is the currently selected language.

##### Client-Side

To render a translated string in your components, utilize the `useTranslation` hook:

```TypeScript
import { useTranslation } from "next-i18next";

function Component() {
	const { t } = useTranslation("nameSpace");

	return(
	<div>
		{t("key1")}
	</div>
	);
}
```





