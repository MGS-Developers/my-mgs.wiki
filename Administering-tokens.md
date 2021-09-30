If you're helping to administer MyMGS' token system, you'll need to know how to create, edit, and delete tokens with a range of permission configurations. This guide explains how they work.

## Creating a token
1. Log in with your own token, which must have the `token` permission enabled.
2. Select 'Tokens' in the sidebar
3. Visit [this password generator website](https://passwordsgenerator.net/) in a new tab. Ensure you're generating a password of at least length 16 (there's no upper length limit). Click "Generate password", and copy the output.
4. Back in MyMGS, click "Add new", and paste in the password into the pop-up that appears. The Admin Dashboard will now be unable to show you the password again.
5. Into the "Owner" field, enter something to identify the intended owner of the token, usually their name.

6. The "Perms" field contains a series of checkboxes. **Only tick any of these if you intend the token owner to have full read/write access to every single item in that category.** For example, checking `clubs` will allow the token owner to create, edit, and delete any club at all. This is usually **not** what you want.

7. The "Resources" field allows you to specify a comma-separated list of resources the token owner should be able to access (this includes reading, editing, and deleting).

    Resources need to be specified in the form of `type/id`. For example, a club with ID '123AB' would be specified as `clubs/123AB`. An easy way to get this pair is to visit the editing page of the resource through the Admin Dashboard and copy the last portion of the web address.
    
    For example, to give a user permission to access cyberSoc, visit the editing page for this club, and copy the portion of the web address shown in red (not including the / before 'club'):

    ![Demonstrating the URL to use](https://firebasestorage.googleapis.com/v0/b/my-mgs-app.appspot.com/o/cc1267f5-58af-476e-ba7b-8de39e44fd80.png?alt=media&token=5b0db72d-4923-459c-8010-a22a8d64ebd8)

    You can provide the token owner with access to multiple resources by specifying multiple comma-separated identifiers, like this:

    ![Multiple resources](https://firebasestorage.googleapis.com/v0/b/my-mgs-app.appspot.com/o/a9c00e3b-1c43-4d79-b573-820c98a3d999.png?alt=media&token=2c3fcd9b-410b-45ff-b72d-a30b568d51bc)

    The Resources input field will automatically make slight corrections to ensure you don't accidentally include spaces between commas.

8. Click "Save", and your token is ready to use! Send the original token generated through passwordsgenerator.net in step 3 to the intended user — this is what they'll need to enter to sign in. Make sure to point them to the correct address, too: https://admin.mymgs.link.

    Remind users to write their token down somewhere safe, as there's no automated reset process.

### What if the item they need to edit doesn't exist yet?
No problem! If you want the token owner to _create_ the item their token will be valid for, this is also possible.

Simply open the appropriate editing tab for the intended resource type, and click "Add new". Then, copy the ID shown in the web address (as explained in step 7). Don't actually click "Save", as this would create an empty item which may look weird to users.

You can now add this ID to the user's token, just like normal. They'll then be able to create the item through their dashboard.

## Editing and deleting tokens
1. After signing in, select the "Tokens" tab.
2. Choose the name of the token owner from the list.
3. Make any edits, and click "Save". For security reasons, you cannot change the token itself. If the user has forgotten their token, you must delete the old token and create a new one entirely.
