1. You're going to need Node.js and the NPM package manager, which you can get [here](https://nodejs.org/en/).
2. Get the Mechmania command line tools by running the command `npm i -g mechmania`. You will need this to upload your bots!
3. Choose the starter pack you want (Java/Python) and either clone/download it or fork it.
4. Use `mm register` in the command line to register your team. Do this only ONCE per team. Other team members should use `mm login [passphrase]` to log in to your account
5. Use `mm push <directory> [test]` to push your bot into the arena! `<directory>` is going to be the directory your starter pack is currently in. You can push once per minute, so push early and push often. 
     * We have two servers this year, so you can push your bot to `test` while you're developing your bot and `main` when you're ready to start the competition. 
     * Only the XP you gain in the `main` server will be counted!!
     * Your bots will be pushed to the test server by default. To push to the main server, you can use `mm push <directory> --main`

You can use `mm --help` to get a list of all the commands you have available too