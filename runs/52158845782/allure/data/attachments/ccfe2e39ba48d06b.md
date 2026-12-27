# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: homepage.spec.ts >> logout link exist test
- Location: tests/homepage.spec.ts:25:2

# Error details

```
TimeoutError: page.goto: Timeout 30000ms exceeded.
Call log:
  - navigating to "https://naveenautomationlabs.com/opencart/index.php?route=account/login", waiting until "load"

```

# Test source

```ts
  1  | import { Locator, Page } from "@playwright/test";
  2  | import { BasePage } from "./BasePage";
  3  | 
  4  | export class LoginPage extends BasePage{
  5  |   //private Locators:
  6  | 
  7  |   private readonly emailId: Locator;
  8  |   private readonly password: Locator;
  9  |   private readonly loginBtn: Locator;
  10 |   private readonly forgottenPasswordLink: Locator;
  11 |   //private readonly logo: Locator;
  12 |   private readonly loginErrorMessage: Locator;
  13 |   private readonly registerLink: Locator;
  14 | 
  15 |   //constructor of the class .. and initialize the locators
  16 |   constructor(page:Page){
  17 |       super(page);// super is used to call the parent class i.e BasePage class constructor
  18 |       //and the BasePage class constructor is also waiting and saying please give me the page
  19 | 
  20 |       this.emailId = page.getByRole('textbox' , {name:'E-Mail Address'});
  21 |       this.password = page.getByRole('textbox' , {name: 'Password'});
  22 |       this.loginBtn = page.getByRole('button', {name: 'Login'});
  23 |       this.forgottenPasswordLink = page.getByRole('link',{name: 'Forgotten Password'}).first();
  24 |      // this.logo = page.getByAltText('naveenopencart');
  25 |       this.loginErrorMessage = page.locator('.alert.alert-danger.alert-dismissible');
  26 |       this.registerLink = page.getByRole('link', {name: 'Register'});
  27 |   }
  28 |    
  29 |   //public page actions(methods)/behaviour:
  30 | 
  31 |   async goToLoginPage(): Promise<void>{
> 32 |       await this.page.goto('/opencart/index.php?route=account/login');
     |                       ^ TimeoutError: page.goto: Timeout 30000ms exceeded.
  33 |   }
  34 |   async getLoginPageTitle(): Promise<string>{
  35 |       return await this.page.title();
  36 |   }
  37 | 
  38 |   async isForgotPasswordLinkExist(): Promise<boolean>{
  39 |       return await this.forgottenPasswordLink.isVisible();
  40 |   }
  41 | 
  42 |   async doLogin(username: string , password: string): Promise<void>{
  43 |       console.log(`Use creds :  ${username}`);
  44 |       await this.emailId.fill(username);
  45 |       await this.password.fill(password);
  46 |       await this.loginBtn.click();
  47 |   }
  48 | 
  49 |   async isInvalidLoginErrorDisplayed(): Promise<boolean>{
  50 |     return await this.loginErrorMessage.isVisible();
  51 | }
  52 | async goToRegisterPage(): Promise<void>{
  53 |     await this.registerLink.click();
  54 | }
  55 | 
  56 | }
```