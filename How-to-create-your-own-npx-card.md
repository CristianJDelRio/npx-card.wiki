# How to create your own presentation card


Before starting, it's important to mention that My version is a less fancy interpretation of the one that anmol098 created [here](https://github.com/anmol098/npx_card) So please, give him a star for his awesome work.

I hope you already gave him a start... and now, that we are getting stars let's give one to this repo too  :joy: 

Well, let's start.

## Cloning the Repo

1. Be sure to give this repo a star :joy:
2. Fork this repo to have your own version
3. Clone your "forked" version into your own machine


## Editing

1. Open the repo into the editor you prefer
2. Edit the `package.json` file in order to change the author, the description, and if you consider the project version.
3. To change the messages you can change the fields of this [object](https://github.com/CristianJDelRio/npx-card/blob/ae841f00064be7277ba0e6a86f66c7d9fdb9f638/card.js#L11) 
4. If you want to change the colors and/or the text style, you can change the `chalk` functions you are invoking. If you need more information on how to do that, check the chalk library [npm site](https://www.npmjs.com/package/chalk)
5. If you require, edit the README.md file, just do not remove anmol098 credits, he really did an awesome job.


## Register in NPM

1. If you already have an account in npm jump to the next section
2. Register into npm official website by clicking [here](https://www.npmjs.com/signup)
3. You'll get a confirmation email into the email inbox you registered. So please, let's check your email account.
4. To login to npm in your machine type this command `npm login` and populate the information npm requires

## Publishing Your project

1. Once you're feeling satisfied with the changes you made, let's make a commit and push.
2. Depending on the changes you made, maybe you'll consider running a `npm version ${exact_version or change type}` If you need more info [check](https://docs.npmjs.com/cli/v7/commands/npm-version) this out
3. Run the command `npm publish` and that's it