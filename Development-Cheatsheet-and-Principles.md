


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
 
To translate a particular word or sentence, ensure that the relevant key exists in all applicable language files. `i18next `also supports parameters and alternative translations based a nummeric value (e.g., singular / plural / zero), which is handled via a [suffix](https://www.i18next.com/translation-function/plurals).

#### Performing In-Code Translations

##### Server Site
Adding your translation data into `/apps/site/public/locales/{language}/{namespace}.json`

> Be aware: When adding new keys to the JSON, you need to restart you server. A site reload is not enough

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

### React Hotkeys hook

For applying Hotkeys functionality we used react-hotkeys-hook package.

The package has three main functions.
* useHotkeys: This hook allows us to listen to hotkeys in a declarative way and execute a callback function once the user presses down the given hotkey.
* useRecordHotkeys: This hook allows you to record a hotkey stroke by the user
* isHotkeyPressed: This function allows us to check if the user is currently pressing down a key.

An example for isHotkeyPressed

```TypeScript
import { isHotkeyPressed } from 'react-hotkeys-hook';

function Component() {
  const [count, setCount] = useState(0);

  const onClick = () => isHotkeyPressed('shift') ? setCount(count - 1) : setCount(count + 1);

  return (
    <div>
      <p>The count is: {count}</p>
      <button onClick={onClick}>Alter the count</button>
    </div>
  )
}
```

More information and examples are on their website: https://www.npmjs.com/package/react-hotkeys-hook

### Local Storage
We have a library for type safe loading and saving data to local storage. 

```ts
loadFromLocalStorage("test_key");
saveToLocalStorage("test_key", new Date());
```
For this you need to define the storage schema inside the `LocalStorageKeyTypeMap`. E.g. `["test_key"]: Date | { test: string } | number | { objDate: Date };`
Try to avoid `window.localStorage`.

## Package and Project Management

### NPM Packages and Updates
- `npm update`: Aktualisiert alle Pakete bei denen die Wanted version es zulässt
- `npm outdated`: Gibt eine Liste an über veraltete Pakete. Es wird nichts geändert
- Updates von minor version:
```
npx npm-check-updates --target minor -u
npm install
```
### Nx migrations

```
npm install
npx nx migrate latest --interactive
```
Nun wurde eine Migration-Datei angelegt. Um diese auszuführen 
```
npm install # erneutes ausführen wichtig!
npx nx migrate --run-migrations --create-commits
npx nx show projects
```
`--create-commits` wenn man commits für die einzelnen steps möchte. Bei Problemen prüfen:
```
nx migrate check
```
### Adding a Library