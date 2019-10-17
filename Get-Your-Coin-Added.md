It's super easy to add your own coin to Node Noodle!

Here's how.  Clone the git repo, and edit the following file: **[config.go](https://github.com/ConsulTent/Node-Noodle/blob/master/config.go)**

You don't need to know go, just a bit of Json will do.   You will need to read and understand [config.go Explained](https://github.com/ConsulTent/Node-Noodle/wiki/config.go-Explained)

Make sure you test the commands using your coin, and run the **json** parts through a linter,
or if you have golang installed, run: 

*go test*

Which will auto-lint for you.

Finally, do a **PR** and we'll release the binary on our next release cycle!

If you do not have the technical skills, no worries.  Just open an [Issue](https://github.com/ConsulTent/Node-Noodle/issues/new) and make sure to specify the label *"Add Coin"* and we will try to add it ourselves.