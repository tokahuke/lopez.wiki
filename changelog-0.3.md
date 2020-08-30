This is another huge release in which much has changed. Here are some key points:

* Set-variables were introduced to make the number of environment variables smaller. Now, you can configure Lopez directly in your `.lcd` file. Of course "CLI-ish" things are kept in the CLI.
* We changed the syntax of selection rules to something much more expressive, introducing extractors, aggregators and transformers in order to avoid post-processing. This is not backwards compatible at all, though.
* We now have a small, but functional [wiki](https://github.com/tokahuke/lopez/wiki), where you can get started using Lopez.
* Besides `validating` your configurations, you can now `test` them against a supplied URL.
