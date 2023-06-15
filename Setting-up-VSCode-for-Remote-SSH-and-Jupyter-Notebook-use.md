# Installing VSCode

If you haven't used VSCode before, you should definitely check it out.

If you use homebrew on you Mac laptop, you can easily install it with:

```bash
brew install --cask visual-studio-code
```

Or alternatively, you can manually download a [VSCode installer](https://code.visualstudio.com/Download) from Microsoft and follow the instruction to install it.

## Installing extensions
Once you've installed VSCode and have it running, you'll want to install some extensions to enable functionality that will make us much more productive working with the server. VSCode has great documentation, so you can read more about how to do that [here](https://code.visualstudio.com/docs/editor/extension-marketplace).

There are thousands of extensions, but here are a few we will want to use in particular:

* [Remote - SSH](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh)
* [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)

Once these are installed in VSCode, and you've done everything in the [SSH setup](https://github.com/uwescience/DSSG2023-Groundwater/wiki/Tips-for-getting-set-up-using-the-server-over-ssh), the connecting to the `dssg` server should Just Work™

* Here's a [tutorial on using VSCode for remote development](https://code.visualstudio.com/docs/remote/ssh)
* Here's one for [using Jupyter in VSCode](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)
* Also a couple of guides on Git: [Introduction to Git in VS Code](https://code.visualstudio.com/docs/sourcecontrol/intro-to-git)and [Using Git source control in VS Code](https://code.visualstudio.com/docs/sourcecontrol/overview)

And these things should all work seamlessly together!

***Stay tuned for details on connecting to Jupyter with VSCode on the server!***