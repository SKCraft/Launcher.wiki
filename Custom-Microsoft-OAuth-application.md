When you log in to a Microsoft account in the launcher, you see this screen:

![Microsoft authentication screen showing SKCraft launcher](https://i.witch.press/WY40qsil.png)

You may wish to create a custom OAuth application to remove the reference to "SKCraft Launcher"

## Creating a custom OAuth application

1. Read [Microsoft's quick-start guide](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app). Note that you want to make an app for "Mobile and desktop applications" - you set this in the dropdown next to the redirect URI.
2. Navigate to the Authentication tab on the left of the app's management page, and add a new redirect URI to `http://localhost`:

![Screenshot showing the process for adding a new redirect URI](https://cdn.discordapp.com/attachments/943616027911135292/943638109642457148/shot-160222-223530.png)

3. Scroll down and ensure the required features are enabled:
  - Personal Microsoft accounts only
  - Live SDK support: yes
  - Allow public client flows: yes

![Screenshot of extra settings](https://cdn.discordapp.com/attachments/943616027911135292/943638109910884382/shot-160222-223709.png)

4. Put the client ID of your new app in `launcher.properties`
5. Test the login process; you will have to authorize the new app!