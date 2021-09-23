This setup is required only the first time the Slack bot is created. Ideally, you will use a secondary Slack Workspace to avoid event collisions (multiple bots handling same event), functionality overlap, channel & notification spam, etc.

Please **read the full page** and **start the local app** before starting with this guide. Also, if you have not done so, read and follow the Quick start guide on the README.md file.

## Slack Setup

1. Go to https://api.slack.com/apps

![Screen Shot 2020-10-29 at 12 36 56 PM](https://user-images.githubusercontent.com/953140/97615781-1f217b00-19f2-11eb-8660-abf76a097777.png)

2. Select **Create New App** button, fill in all the required fields, and click on **Create App**.

![Screen Shot 2020-10-29 at 12 36 51 PM](https://user-images.githubusercontent.com/953140/97615871-37919580-19f2-11eb-8158-7fd0abbf0b2b.png)

3. Go to **OAuth & Permissions**, scroll down, and add the following **Bot Token Scopes**: 

* channels:history
* channels:read
* chat:write
* reactions:read
* users.profile:read
* users:read
* users:read.email

![Screen Shot 2020-10-29 at 12 46 33 PM](https://user-images.githubusercontent.com/953140/97616330-ca323480-19f2-11eb-9673-603abcd79280.png)

4. Once these scopes are in place, scroll up and click on **Install App to Workspace**.

![Screen Shot 2020-10-29 at 12 46 44 PM](https://user-images.githubusercontent.com/953140/97616518-09608580-19f3-11eb-8c4b-9f89d3157fba.png)

5. After the app is correctly installed, copy your bot token, save it to `.env`, and restart the server.

* If running on the foreground, kill `docker-compose` with Ctrl+C and start it again.
* If running on the background, run `docker-compose restart`.

6. On a **new browser tab/window**, open the [ngrok inspector](http://localhost:4040) and copy the public https URL.
> if you don't have already install ngrok please download and install from here [Ngrok Download](https://ngrok.com/download)

![Screen Shot 2020-10-29 at 12 49 22 PM](https://user-images.githubusercontent.com/953140/97616946-8ee43580-19f3-11eb-9027-dc8717e32113.png)

7. Go to **Event Subscriptions** and turn it on. Paste the ngrok URL into the URL field, it must get the **green verified checkmark** to work.

![Screen Shot 2020-10-29 at 12 50 13 PM](https://user-images.githubusercontent.com/953140/97617056-b0ddb800-19f3-11eb-9e56-e9edc0fe5294.png)

8. Click on **Subscribe to bot events** and subscribe to the following events:

* message.channels
* reaction_added
* reaction_removed

![Screen Shot 2020-10-29 at 12 54 31 PM](https://user-images.githubusercontent.com/953140/97617223-e5517400-19f3-11eb-837a-71ee84ea0dbb.png)

9. Click on **Save Changes**.

10. In your Slack Workspace, **invite the bot** to a channel `/invite @botname` and test by sending a message like: `test ++`

**Done!**

## Important Notes

* ngrok URLs expire after 8 hours, that means you will need to restart your local development server after that time.
* Every time ngrok starts will assign a new URL, therefore you will need to update the URL used in "Event Subscriptions".