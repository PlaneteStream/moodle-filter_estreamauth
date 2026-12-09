# Planet eStream Authentication Plugin

The Planet eStream Authentication Plugin automatically authenticates users viewing embedded
Planet eStream content within Moodle, so they are not asked to sign in to Planet eStream each
time they view it.

When a Planet eStream editor plugin inserts content into Moodle, it writes a placeholder in
place of the viewer's identity rather than a fixed user. This filter replaces that placeholder,
at the point the page is rendered, with the identity of the user currently viewing it. Each user
is therefore recognised as themselves, rather than as whoever originally added the content.

Because the filter acts wherever Moodle renders filtered text, it applies to embedded Planet
eStream content throughout a site, not only to quizzes. This includes course pages and summaries,
labels, book chapters, forum posts and assignment submissions, as well as embedded Planet eStream
quizzes.

Requirements
------------

Planet eStream 6.2 or later.

Each user's Moodle user name must match a user name within your Planet eStream installation. If
the Planet eStream assignment submission plugin is configured to use email addresses instead of
user names, the user's Moodle email address must match instead.

This filter should be installed alongside the Planet eStream editor plugin (tiny_estream, or the
legacy atto_planetestream). Content inserted by those plugins depends on this filter to resolve
the viewer's identity. Without it, embedded Planet eStream content will prompt each user to sign
in to Planet eStream separately.

Installation Instructions
-------------------------


Within the Site administration section in Moodle, select "Plugins" and then "Install add-ons".

From the Plugin type drop down list, select Text filter (filter).

Drag and drop the eStreamAuth.zip file into the Zip package area (or click "Choose a file..")

Tick the Acknowledgement tick-box, if you agree to the statement.

Click the "Install add-on from the ZIP file" button, a page will be displayed showing a "Validation passed" message.

Click the "Install add-on!" button at the bottom of the page.

The plugins page will be displayed showing the Planet eStream Authentication Plugin as "To be installed".

Click the "Upgrade Moodle database now" button.

Click "Continue" on the next screen to proceed to the Manage Filters page.

Within the drop down list adjacent to the Planet eStream Authentication Plugin, select "On".

The page will automatically refresh and the filter will be activated - no additional configuration of the filter is required

Ensure that the filter is listed below "Multimedia plugins" in the list.

Troubleshooting
---------------

If users are asked to sign in to Planet eStream when viewing embedded content, check that this
filter is installed and switched on, and that it appears below "Multimedia plugins" in the
Manage Filters list.
