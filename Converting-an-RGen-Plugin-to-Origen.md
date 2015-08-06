* Create the repo on github. The name of it should correspond to what the gem name will be
  and this must be different from the FSL internal name.

If you want to release full project history (preferred if you are sure there is
no FSL proprietary stuff in its history):

  * Point to latest RGen
  * Add user aliases to config/application.rb (don't need to check them in), if you need
    that to correctly identify users (may need to run convert first to find out, though
    most users should resolve fine):

    config.user_aliases = {
      'Jiang Liu' => 'Jiang Liu-B20251',
    }

  * Run 'rake git:convert', when prompted enter the github url, e.g.
    git@github.com:Origen-SDK/origen_jtag.git

  * Add your Freescale email addresses to your Github account and all of your commits
    should be correctly associated with you.

If not preserving history:

  * Add this .gitignore file to the root directory:
    https://github.com/Origen-SDK/origen_jtag/blob/master/.gitignore

  * Follow the instructions on the repo homepage on Github to do the initial commit.

Now start the conversion to Origen...

* Create a new workspace from the new Git repo, e.g.  
  git clone git@github.com:Origen-SDK/origen_jtag.git

* Make sure it works under RGen first to make sure everything has been included in the
  new Git repo, e.g. run any tests that it has.

* Update config/application.rb to point to the external repo, see:
  https://github.com/Origen-SDK/origen_jtag/commit/fcb1409881e9ff302ebd14676fbd5801addadf77

* Update web site config to deploy externally, note the after_release_email hook should be
  modified to remove the archive switch which deploy-to-git does not support, see:
  https://github.com/Origen-SDK/origen_jtag/commit/3b8f817edd059fa32e6157ef51e632b33e8b0ceb

* Add the LGPL license:
  https://github.com/Origen-SDK/origen_jtag/blob/master/LICENSE
  
* Add a README as you see fit.

* Change RGen references to Origen:
  * perl -pi -e 's/rgen/origen/g' `find . -name "*.rb" -o -name "*.md*"`
  * perl -pi -e 's/RGen/Origen/g' `find . -name "*.rb" -o -name "*.md*"`

* Move any files to the new name as required, e.g.
  * git mv rgen_jtag.gemspec origen_jtag.gemspec
  * git mv lib/rgen_jtag.rb lib/origen_jtag.rb
  * git mv lib/jtag lib/origen_jtag

* Edit .gemspec to remove any rgen references, point to external website, and any other
  edits as required.

* Clean up environment file definitions as required. e.g.
  https://github.com/Origen-SDK/origen_jtag/commit/c669585068636eea040a665361ab8176c5585c95

* Replace new namespace if required, e.g.
  * perl -pi -e 's/module JTAG/module OrigenJTAG/g' `find . -name "*.rb" -o -name "*.md*"`

* Take the opportunity to remove executable status from non-bin files:
  * chmod -x `find . -type f`
  * chmod +x `find ./bin -type f`

* Change rgen references in Rakefile and Gemfile as required

* Remove FSL gem server from Gemfile

* Remove all users. The admin requirement to release has been removed from Origen and it is
  not clear yet if a users list is required, at the very least the API to define them will
  likely change.
  https://github.com/Origen-SDK/origen_jtag/commit/c7d2192e8411108d9c71406509d47b185393d4c6

* Delete config/pdm_component.rb
  https://github.com/Origen-SDK/origen_jtag/commit/ca879dc7c8f7a7d6e57dd598d96e018dfaf27297

* Try it:
  * cd <origen workspace>
  * source source_setup
  * cd <plugin workspace>
  * origen -v

* Try tests and fix as required

* Try web build and fix as required, update any changes to instructions as required.
  Note that some new markup is required for the Navbar, just copy the <li> items as required:
  https://github.com/Origen-SDK/origen_jtag/blob/master/templates/web/partials/_navbar.html.erb

* Point the web directory to this github repo, obviously change the sub directory at the end
  to one named after your plugin:
  https://github.com/Origen-SDK/origen_jtag/commit/98986216bdda06246572d52330a689a25ade007b

* Try and deploy it: origen web compile -r -a

* Add common dot files if not there already:
  https://github.com/Origen-SDK/origen_jtag/commit/632934fdce292d70023dc74b140d7331a8b50acc

* Setup badges for open source continuous integration service in the README if desired.

* Set yourself up with an account on rubygems.org so that you can publish gems, go to your
  edit profile page and follow the instructions at the bottom to setup API access.

* Run origen rc tag to release an initial version. Choose a version < 0 for the first release,
  e.g. 0.5.0. By version 1 the API should be considered frozen, so let's number them all on
  version 0 for now so that we have a bit of wiggle room for new applications/users coming
  on board.

