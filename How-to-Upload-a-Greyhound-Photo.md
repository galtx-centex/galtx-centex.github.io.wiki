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

# Commit the upload

Scroll down to the _Commit changes_ section.

Use a short commit message, for example:

```text
Upload Ricky photo
```

Commit the upload to the main branch.

# Wait for the photo workflow

Committing a change to the `uploads` folder on the main branch automatically starts the [Add Greyhound Photos](https://github.com/galtx-centex/galtx-centex.github.io/actions/workflows/add-greyhound-photos.yml) workflow.

The workflow processes every supported photo in the `uploads` folder. For each photo, it will:

1. Resize and move the photo to the `img` folder.
1. Create a thumbnail in the `img/thm` folder.
1. Update the greyhound's website record to use the photo.
1. Remove the original file from the `uploads` folder.
1. Commit and push those changes to the main branch.

# Check the website

After the workflow finishes, the website will publish automatically.

Open the greyhound's page and check that the new photo appears.
