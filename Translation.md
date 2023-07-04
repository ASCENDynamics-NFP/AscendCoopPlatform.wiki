# Implementing Translations in Ionic with ngx-translate

## Step 1: Installing ngx-translate

To use ngx-translate, you will first need to install it and its HTTP loader package with the following commands:

```bash
npm install @ngx-translate/core @ngx-translate/http-loader --save
```

## Step 2: Importing ngx-translate into your app module

In your `main.ts`, import the necessary ngx-translate modules and configure them as follows:

```typescript
import {HttpClientModule, HttpClient} from "@angular/common/http";
import {TranslateModule, TranslateLoader} from "@ngx-translate/core";
import {TranslateHttpLoader} from "@ngx-translate/http-loader";

// create a factory function that returns a new instance of TranslateHttpLoader
export function createTranslateLoader(http: HttpClient) {
  return new TranslateHttpLoader(http, "./assets/i18n/", ".json");
}


bootstrapApplication(AppComponent, {
  providers: [
    importProvidersFrom(HttpClientModule),
    importProvidersFrom(
      TranslateModule.forRoot({
        loader: {
          provide: TranslateLoader,
          useFactory: createTranslateLoader,
          deps: [HttpClient],
        },
      }),
    ),
  ],
});
```

This configuration will tell ngx-translate to load translations from JSON files in the `assets/i18n/` directory.

## Step 3: Including ngx-translate in your components

You will need to include the `TranslateModule` in any component that requires translation services. For example:

```typescript
import {CommonModule} from "@angular/common";
import {FormsModule} from "@angular/forms";
import {IonicModule} from "@ionic/angular";
import {TranslateModule} from "@ngx-translate/core";

@Component({
  selector: "app-user-settings",
  templateUrl: "./user-settings.page.html",
  styleUrls: ["./user-settings.page.scss"],
  standalone: true,
  imports: [
    IonicModule,
    CommonModule,
    FormsModule,
    TranslateModule,
  ],
})
```

## Step 4: Using the translation service

With the ngx-translate core module now imported into your components, you can inject the `TranslateService` and use it to get translations. In your components, you can use it to switch languages, translate keys, etc. 

## Step 5: Creating translation files

Create translation files for each language you plan to support in your application. These files should be in the `assets/i18n/` directory and named with the pattern `lang.json` where `lang` is the language code (e.g., `en.json`, `fr.json`).

```json
// en.json
{
  "Login": "Login",
  "Sign Up": "Sign Up",
  "Group List": "Group List",
  "menu": { // menu component
    "title": "ASCENDynamics NFP"
  },
  "user": { // user modules
    "login": { // login page in user module
      "title": "Login",
      "email_label": "Email:",
      "email_error": "Please insert your email"
    },
    "signup": { // signup page in user module
      "title": "Sign Up",
      "email_label": "Email:",
      "email_error": "Please insert your email"
    },
   "profile": {}
   // etc...
  },
  "group": {}
}
```

```json
// fr.json
{
  "Login": "Connexion",
  "Sign Up": "Inscription",
  "Group List": "Liste de groupes",
  "menu": { // menu component
    "title": "ASCENDynamics NFP"
  },
  "user": { // user modules
    "login": { // login page in user module
      "title": "Connexion",
      "email_label": "Email:",
      "email_error": "Veuillez insérer votre email"
    },
    "signup": { // signup page in user module
      "title": "Inscription",
      "email_label": "Email:",
      "email_error": "Veuillez insérer votre email"
    },
   "profile": {}
   // etc...
  },
  "group": {}
}
```

## Step 6: Updating your html

Add `translate` to your html tags.  `<ion-label translate>user.success_message</ion-label>`

That's it! You've successfully added ngx-translate to your Ionic app! Now, you can start using it to provide translations for different languages.

## Step 7: Updating your TypeScript class variables

Import the TranslateService to translate text before displaying it into the UI.  Use `this.translate.onLangChange.subscribe();` to monitor for language changes and update the values.

```typescript
import {TranslateService, LangChangeEvent} from "@ngx-translate/core";

export class MenuComponent {
  public guestPages: any = {user: [], group: []};

  constructor(
    private translate: TranslateService,
  ) {
    this.translateGuestItems();

    this.translate.onLangChange.subscribe((event: LangChangeEvent) => {
      // Do something with the updated translations
        this.translateGuestItems();
    });
  }

  translateGuestItems() {
    const userItems = [
      {title: "Login", url: "user-login", icon: "mail"},
      {title: "Signup", url: "user-signup", icon: "paper-plane"},
    ];
    const groupItems = [
      {title: "Group List", url: "group-list", icon: "warning"},
      {title: "Group Profile", url: "group-profile", icon: "warning"},
      {title: "Group Detail", url: "group-detail", icon: "heart"},
      {title: "Group Members", url: "group-members", icon: "warning"},
    ];

    this.guestPages = {
      user: userItems.map((item) => ({
        ...item,
        title: this.translate.instant(item.title),
      })),
      group: groupItems.map((item) => ({
        ...item,
        title: this.translate.instant(item.title),
      })),
    };
  }
}
```