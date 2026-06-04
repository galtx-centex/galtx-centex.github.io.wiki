# Upload the photo

Start by finding the unique ID name for the greyhound. This is not always the same as the greyhound's name.

This can be found by looking at the URL of the greyhound's webpage. For example, if the greyhound's page is:

```text
https://galtx-centex.org/greyhounds/ricky/
```

then the greyhound's ID name is:

```text
ricky
```

Next, go to the website repository:

[galtx-centex/galtx-centex.github.io](https://github.com/galtx-centex/galtx-centex.github.io)

Open the `uploads` folder, then click _Add file_ and _Upload files_.

Drag the greyhound's photo onto the page. Rename the photo using the greyhound's ID name, for example:

```text
uploads/ricky.jpg
```

JPG, JPEG, PNG, GIF, WEBP, and HEIC files are supported.

# Commit the upload

Scroll down to the _Commit changes_ section.

Use a short commit message, for example:

```text
Upload Ricky photo
```

Commit the upload to the main branch.

# Run the photo workflow

Go to the [Add Greyhound Photos](https://github.com/galtx-centex/galtx-centex.github.io/actions/workflows/add-greyhound-photos.yml) workflow.

Click the _Run workflow_ button.

Enter the greyhound's ID name in the _name_ field.

Enter the uploaded photo path in the _photo_ field, for example:

```text
uploads/ricky.jpg
```

Click the green _Run workflow_ button.

The workflow will resize the photo, create the thumbnail, update the greyhound's website record, and remove the uploaded file from the `uploads` folder.

# Check the website

After the workflow finishes, the website will publish automatically.

Open the greyhound's page and check that the new photo appears.
