We are unsure of how many releases were before this. However, this release is the point at which the site was when we were handed it. It was a WordPress Multisite with a whole new theme for each language, as can be seen in the themes directory where one can find the "ct", "ct_en", "ct_rus", "ct_fi" themes.

# Moving forward
It was therefore decided to issue a new installation of WordPress, which would not be a Multisite (as this appeared to be an extremely inefficient way of displaying different languages for the site) and would consist of only a single "ct" theme which would have all strings, file names, etc. be based off English, to standardise the language used for future developers.

## Translations
To translate the website, WPML and some of its module plugins would be used. The module plugins, including string and media translation, would help us translate not only the basic pages and posts, but also the strings built in to the theme and, if the situation required, media too.

## The theme
Making the theme much more flexible and customisable for the client was a top priority, on top of making the basic style and content changes originally requested by the client. With this in mind, we overhauled almost the entire theme, allowing for the future where features such as the client ribbon above the footer, CT's company details (displayed in the footer, header and on the contact page), etc. to be editable by the client or any future developers without the need to touch the template code.

### What elements are flexible now?
1. Client logos are now generated depending on what files are on the filesystem in the theme "/img/clients/" folder. any files with "-OLD" appended to the filename are not included.
1. Company details (Name, Type, E-mail, Website, Copyright, Primary Phone Number, Secondary Phone Number, etc.)
1. String and Page translations (Using WPML)

View the full [Changelog here](https://github.com/Saborknight/ct-translations/releases/tag/v2.0.0).