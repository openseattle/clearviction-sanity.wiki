# Working with calculator config

## Config in the Sanity repo

In the [Sanity repo](https://github.com/openseattle/clearviction-sanity), the `./schemas` folder, live all of the Sanity config schemas, which are Javascript objects that describe the shape of all of the configuration objects, and calculator page fields.

<img src="https://res.cloudinary.com/eleni/image/upload/v1679429293/379ff76235f94645e5699e24ac54c774_ju5xg7.png" width="300" />

If you need to create, update or delete a field (pages, sections, questions, etc) in the Sanity studio Calculator Config or Calculator Page, it first needs to be added into its respective schema file. For example, if we wanted to add a new link to a new type of feedback form, first we would need to create an object for it and pop it into place:

<img src="https://res.cloudinary.com/eleni/image/upload/v1679429567/f651c80562217435b4bf706e3d27a045_pqyomx.png" width="600" />

### Deploy repo changes

1. Commit and push your changes, open a PR, and have it reviewed
2. Have the changes merged to main

## Syncing changes

### Sanity CLI

* Download the Sanity CLI by running `npm install -g @sanity/cli`.
* Login to Sanity CLI with the same login as Sanity Studio `sanity login`, and follow prompts.
* Run `sanity deploy`

### Clearviction repo

* In the [clearviction repo](https://github.com/openseattle/clearviction-wa), the `/utils` folder contains files that link the repo to the sanity repo, and also must be updated to match the new schema changes. 

> NOTE: If you create a new object in the schema config file, you will have to update the `/utils` file. However, if you update a nested object, you should not have to make any changes. Ex: in the previous above image, if you added a new field to the feedback object, you would not need to update the file.

<img src="https://res.cloudinary.com/eleni/image/upload/v1679430387/f3f262b210b8f59e40ad5a724d6e8796_esknyo.png" width="800" />

* Commit and push your changes, open a PR, and have it reviewed
* Have the changes merged to main

  > Now you are ready to work with the Sanity Studio CMS 🥳

# Working with Sanity studio
## Get permissions

First you will need to request Editor permissions on [Sanity Studio](https://clearviction.sanity.studio/desk) from the maintainer. They will send you a invitation email.

## Login

When you login you should be directed to the main page and it should look like this:

<img src="https://res.cloudinary.com/eleni/image/upload/v1679424747/7c2847d1fb6441027a51cfc9b7a4a54f_h0dtvt.png" alt=""  width="800" />

# Working with calculator pages

## View, edit, and create

Click on `Calculator Page` to view a full list of pages:

<img src="https://res.cloudinary.com/eleni/image/upload/v1679424944/9d1988851600f33e39acb0a574d7267c_tl0mq7.png" alt=""  width="200" />

### To **ADD** a page, click the button, and it will bring up a blank page.

<img src="https://res.cloudinary.com/eleni/image/upload/v1679425957/2981bef152eac72c888a50e407e0903a_vfaszu.png" width="300" />

### To **EDIT** select a page to get started

#### Fill out or update all necessary fields and link any choices:
   - the title and slug fields should following the naming convention, and can be found on the [wiki page](https://github.com/openseattle/clearviction-sanity/wiki/Calculator-page-naming-convention) and Clearviction Figma design pages.
   - clicking generate will create a slug based on the title.
   - the boolean flag fields are used to determine how pages are displayed, so be sure to select all that apply.

<img src="https://res.cloudinary.com/eleni/image/upload/v1679425203/3643fd3e3d5f22bc8e5a506e2d00a7d5_sffczg.png" alt=""  width="600" />

   - when adding a new choice, make sure to label it properly, and add a link to the page that it will navigate to. The following page must be completed before you can link to it, so if you are linking to a new page, you will need to create it first.

<img src="https://res.cloudinary.com/eleni/image/upload/v1679425086/7393b595d6b2f67764f74a0ce42508f3_fzwyf2.png" alt=""  height="800" />


### A note on images

Images cannot be drag/dropped from Google Drive.
You will need to download them to your local environment from the drive, and then you can drag to upload

## Publish changes

Once your changes to a page are ready to be published, click the green Publish button:

<img src="https://res.cloudinary.com/eleni/image/upload/v1679425194/32a0ad452e653f07d909919d6dc9026b_qd2gll.png" width="500" />

## Check Your Work

1. **Local Development:**
   - Ensure you're in the correct branch of the `clearviction-wa` repository.
   - Run `npm run dev` in your terminal to start the development server.
   - Open `http://localhost:3000` in your web browser to review and test your changes locally.

2. **Using the Review Site:**
   Visit the [review site](https://review.clearviction.org) to inspect your Sanity changes. Please note that it may take up to 5 minutes for your changes to appear on the review site after publishing.

   > **Note:** The review site is a staging environment separate from the main site ([clearviction.org](https://clearviction.org)). Its purpose is to facilitate the review of Sanity changes without affecting the live site.
   >
   > **Warning:** The main site undergoes a rebuild every 2 weeks through a predefined mechanism, which also publishes changes from the review site. As a result, your Sanity changes might inadvertently appear on the main site if it's rebuilt during this process.

## Request review

- **Current guidance:** ask a developer in Tech Foundations, who are the permitted reviewers for Github repository changes, to review your work
- If changes are accepted, developers will run a `CURL` command, which will hit a webhook and trigger a redeploy of the production site
