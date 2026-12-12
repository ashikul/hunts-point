"# Ashik-Test-Bot" 

##Setup

npm i

##Run Local

npm run dev

###optional

install https://docs.botframework.com/en-us/tools/bot-framework-emulator/

##Azure CLI commands

npm install -g azure-cli

azure config mode asm

azure login

git push azure master

##Demo Website through Microsoft Azure

http://ashiktestbotdemo.azurewebsites.net/

http://huntspoint.azurewebsites.net

##References

https://docs.botframework.com/en-us/node/builder/overview/#navtitle

https://dev.botframework.com/

https://github.com/Microsoft/BotBuilder/tree/master/Node/examples

https://github.com/Microsoft/BotBuilder-Samples/tree/master/Node

https://www.luis.ai

## Credentials

Do not commit bot passwords, channel secrets, or Slack app secrets. Configure them through the deployment environment or the relevant service's secret store.

The legacy browser chat embeds are disabled. To run the server-side bot, set `MICROSOFT_APP_ID` and `MICROSOFT_APP_PASSWORD` in the deployment environment. Without both, only the site is served. Never put a channel secret in browser HTML.

The legacy interactive map no longer loads a checked-in Google Maps key. The report page links to the public map instead.
