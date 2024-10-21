Pixiv Companion extension allows you to easily share and download artworks. Here's an overview of the features:

- Easily share Artwork using Webhooks (Discord format)
- Download Artworks (require a proxy domain)
- Copy as Phixiv link

### Adding a webhook to the extension
> This will use Discord as example, as it was built to work with Discord in the first place. You can, however, use any kind of webhook as long as it can use the `content` and `username` json fields.

1. Open the channel settings into which you want to share your artworks.
2. Click `Integrations`, then `Webhooks`.
3. Click the `New Webhook` button and change the profile picture to whatever you want. Changing the username will have no effect as it will be overridden by the extension.
4. Click the `Copy Webhook URL` button.
5. Open the extension by clicking its icon.
6. Click the `Settings` button
7. Click the `New Share` button
  a. **Share Name:** Use a name that you will easily recognize later
  b. **Webhook URL:** Paste your Webhook URL here 
  c. **Identity:** The username that will be displayed in the channel.(Will be `Pixiv Companion — <identity>`

You can now share any artwork in this channel by opening the extension on a pixiv artwork page and clicking `Share on Discord`