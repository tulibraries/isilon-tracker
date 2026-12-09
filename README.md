

# Isilon Tracker

This application creates a filetree view of assets stored in the Isilon file storage system. It allows for updating of 
metadata for each object ingested from CSV files exported from the Isilon server. Metadata is meant to facilitate the 
transfer of all data from the Isilon to a new storage system, giving users the ability to track migration status, assign 
users to assets, and assign assets to digital collections for organization and tracking.

## Getting Started

### Install the application

```bash
git clone git@github.com:tulibraries/isilon-tracker
cd isilon-tracker
bundle install
```

* There are some environment variables that need to be set in order for login to work locally. You can find these in the 
* 1Password app, in the "dev team" vault. Search for the "Google OAuth Isilon Tracker Dev" note and execute the
  export commands.

```bash
export GOOGLE_OAUTH_CLIENT_ID=XXXXXXXXXX.apps.googleusercontent.com
export GOOGLE_OAUTH_SECRET=XXXXXXXXXX
```

* Authentication is required. Click on the "Sign in with GoogleOauth2" button and
  connect to your Google account. If you encounter the Google Account Profile Page, return to Isilon tracker
  application and reauthenticate. You should be take to the desired page. NOTE: This is a known issue which
  we will address in a future release.

* To seed initial users from the command line, use the pattern in the following block. Note, the password is
  required, but not used, since this application only uses oauth2 for authentication.

```bash
bundle exec rails runner "pwd = SecureRandom.alphanumeric(16); u = User.create!(name: 'User Name', email: '<TUACCESS_ID>@temple.edu', password: pwd, status: 'active')"

```

* Ingest sample sample data from the repo, if needed (file included in the repo). 

```
bundle exec rails sync:assets[scan_output.applications-backup.csv]

# Run these after full assets ingest is complete.
bundle exec rails sync:post_ingest
```

`sync:post_ingest` runs cleanup_folder_assets, folders:backfill_counts, and duplicates:detect.

* Update existing Isilon assets when their filenames match filenames in ContentDM CSVs. The sync reads every `.csv` from the configured folder, appends `Filename exists in CONTENTdm` to notes, and updates the ContentDM collection.

```bash
bundle exec rails sync:contentdm_filenames
```

In some zsh shells with nomatch turned on, escaping the brackets in this command may be necessary. Alternatively, quote the entire task portion of the command, or add "setopt +o nomatch" to your ~/.zshrc profile to prevent zsh from requiring bracket escaping in Rails commands.

```bash
bundle exec rails sync:assets[\"scan_output.applications-backup.csv\"]
or
bundle exec rails "sync:assets[scan_output.applications-backup.csv]"
```

* Export TIFF rule matches without updating migration statuses

After importing assets, you can export the TIFF comparison matches to a CSV without updating migration statuses. This task processes TIFF files in deposit or media-repository volumes and exports unprocessed/raw duplicates when matching processed versions exist.

`bundle exec rails sync:tiffs_export`

Optional: provide a custom output path or filter by volume name:

`bundle exec rails sync:tiffs_export[log/isilon-tiffs-export.csv,deposit]`

* Install node packages and JS dependencies

```bash
bundle exec yarn install
```

### Start the Application for Development

* Start the development server. This command has built-in watching and auto-recompiling of css/js changes.

```bash
bin/dev
```

* Javascript Filetree explorer view available at /volumes, administrate backend at /admin. Omniauth logins required for both.
  Initial seed creates user templelibraries@gmail.com. Pass in 1Password, if needed.

## Running the Tests

* Build the CSS once before running the specs (CI runs `bin/rails assets:precompile` instead):

```bash
bin/rails dartsass:build
```

* Run `bundle exec rspec` to run the test suite.

* System specs tagged `js: true` run in headless Chrome via [Cuprite](https://github.com/rubycdp/cuprite), configured
  in `spec/rails_helper.rb`. All other system specs use the faster `rack_test` driver.

* No ChromeDriver is needed; Cuprite talks to a locally installed Chrome directly. If Chrome is in a nonstandard
  location, point to it with `BROWSER_PATH`:

```bash
BROWSER_PATH=/path/to/chrome bundle exec rspec
```

* To watch a JavaScript spec run in a visible browser, turn headless mode off and slow each step down (in seconds):

```bash
HEADLESS=false SLOWMO=0.5 bundle exec rspec spec/system/file_tree_spec.rb
```

* When a system spec fails, a screenshot is saved to `tmp/capybara/`. In CI these are uploaded as the `capybara-screenshots`
  workflow artifact.

* Run `bundle exec rubocop` to run the linter. Add the -A flag to autocorrect: `bundle exec rubocop -A` 
