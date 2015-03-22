# Installation[&para;](#Installation)

*   Download the latest binary from the Files tab and extract archive.
*   Move the **Arena.Custom.HDC.WebService.dll** into your ~\Arena\bin folder.
*   Move the **api.ashx** file into your ~\Arena folder.
*   Set Organization Settings
  *   Set **ApiEnabled** to _true_
  *   Make sure **ApiEnforcePersonFieldSecurity** is set to _true_ if you want your API secure.
  *   Starting with Arena 2011.1.200 you should no longer need to set **ApiUrl** and should now be able to leave it blank.
*   Test the interface
  *   Navigate to [http://yourchurch.com/Arena/api.ashx/help](http://yourchurch.com/Arena/api.ashx/help), you should see the standard Arena API help screen.
  *   Next navigate to [http://yourchurch.com/Arena/api.ashx/info](http://yourchurch.com/Arena/api.ashx/info), you should receive a text dump of all the registered API commands that are available.