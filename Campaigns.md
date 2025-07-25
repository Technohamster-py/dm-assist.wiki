# Campaigns
Campaigns allow you to store maps, characters, encounters, and playlists together and load everything at once.

## Creating a New Campaign
Select the menu `Campaign -> New` or press `ctrl + N`.

![create-campaign-dialog.png](illustrations/create-campaign-dialog.png)

In the dialog, enter a name and project folder. The folder must be empty or not exist (the app will create it).

The campaign opens automatically after creation.

## Opening an Existing Campaign
Choose `Campaign -> Open` or press `ctrl + O`.

In the file dialog, select the root campaign folder (containing `campaign.json`).

## Working with a Campaign
Playlists are automatically set when the campaign opens. All music-related work will be saved with the campaign on exit.

A navigation tree appears on the left side.

![campaign-tree.png](illustrations/campaign-tree.png)

Hovering over an element shows interaction buttons.

- Click <img src="static/add.svg" width="20"> on a character to add them to the current encounter or
  <img src="static/edit.svg" width="20"> to open the [editor](https://github.com/Technohamster-py/dm-assist/wiki/Character-editor).

- Click <img src="static/add.svg" width="20"> on an encounter to add it or
  <img src="static/upload.svg" width="20"> to replace the current one.

- Click <img src="static/edit.svg" width="20"> on a map to open it in the main window.

To add files to a campaign, place them in the correct subfolder. Each file type must be in its specific folder.

After adding new files, reload the campaign via `Campaign -> Reload from disk`.

To move a campaign, just move the whole folder to a new location.