The [Markdown tool directory](https://www.markdownguide.org/tools/) is a list of Markdown applications. Each page provides a brief overview of the application and a list of the Markdown syntax elements that are supported.

## Ethics statement

Creating and curating this list has been a labor of love. I don't accept compensation or gifts in exchange for adding applications to this directory. I'm not affiliated with any of the developers of these applications. When necessary, I purchase licenses and subscriptions for these applications. Of course, *The Markdown Guide* is an open source project and I welcome pull requests from readers. Developers are welcome to submit information about their applications.

## List of tools that (may) need to be documented

The Markdown tool directory is a work in progress. I've compiled a list of some applications that I think might need to be documented. This is not a comprehensive list! Feel free to add other tools.

- [MarkdownPad 2](http://www.markdownpad.com)
- pandoc
- [Evernote](https://help.evernote.com/hc/en-us/articles/360001758468)
- [TeXMe](https://github.com/susam/texme)
- nvALT: https://brettterpstra.com/projects/nvalt/
- nvUltra (replacement to nvALT): https://nvultra.com/
- Amazon Chime - https://docs.aws.amazon.com/chime/index.html
- Taskade - https://www.taskade.com/
- [Docs to Markdown - G Suite Marketplace](https://gsuite.google.com/marketplace/app/docs_to_markdown/700168918607)
- [GitHub - rust-lang/mdBook: Create book from markdown files. Like Gitbook but implemented in Rust](https://github.com/rust-lang/mdBook)
- Recheck Hugo since it started using a new Markdown processor 
- Readthedocs
- Mindmapping tool [markmap-lib](https://markmap.js.org)
- dev.to
- [GitHub - docsifyjs/docsify: A magical documentation site generator.](https://github.com/docsifyjs/docsify)
- sourcehut - https://sourcehut.org
- https://document360.io
- Tools listed on [GitHub - BubuAnabelas/awesome-markdown: Delightful Markdown stuff.](https://github.com/BubuAnabelas/awesome-markdown)
- [Turtl: The secure, collaborative notebook | Turtl](https://turtlapp.com/)
- [GitHub - retext-project/retext: ReText: Simple but powerful editor for Markdown and reStructuredText](https://github.com/retext-project/retext)
- [Pleroma](https://pleroma.social/)
- [Discourse](https://www.discourse.org/)
- Drafts [‎Drafts on the App Store](https://apps.apple.com/us/app/drafts-5-capture-act/id1236254471?ign-mpt=uo%3D4)
- “Jupyter Markdown” [Markdown Cells — Jupyter Notebook 6.0.1 documentation](https://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Working%20With%20Markdown%20Cells.html)
- [WriteFreely](https://writefreely.org/)
- Wordpress [Markdown quick reference cheat sheet — Support — WordPress.com](https://en.support.wordpress.com/markdown-quick-reference/)
- Jetpack [Why Bloggers Should Use the Markdown Online Editor](https://jetpack.com/2018/12/15/why-bloggers-should-use-the-markdown-online-editor/?ref=quuu)
- Jupyter
- StackEdit chrome extension [StackEdit Markdown Extension - Chrome Web Store](https://chrome.google.com/webstore/detail/stackedit-markdown-extens/ajehldoplanpchfokmeempkekhnhmoha)
- Sublime Text
- Textmate
- [GitHub - bast/cicero: Serving presentation slides written in Markdown.](https://github.com/bast/cicero)
- Drupal?
- 1Password 
- ReadMe.io ?
- Gitter (chat / collaboration)
- Jira 
- Confluence
- Basecamp?
- Atom
- VS Code [Markdown editing with Visual Studio Code](https://code.visualstudio.com/Docs/languages/markdown)
- Stackoverflow (6/4/20 - they're switching to CommonMark https://meta.stackexchange.com/questions/348746/were-switching-to-commonmark)
- GitHub
	- [GitHub Protips: Tips, tricks, hacks, and secrets from Lee Reilly - The GitHub Blog](https://github.blog/2020-04-09-github-protips-tips-tricks-hacks-and-secrets-from-lee-reilly/#6-must-have-markdown-formatting-tips)
- GitLab
- Jetbrains apps
- Microsoft Word?
  - http://www.writage.com
- Sharepoint
- Saleforce?
- Commento [Commento: A fast, privacy-focused commenting platform](https://commento.io)
- PivotalTracker [Formatting your text with Markdown](https://www.pivotaltracker.com/help/articles/formatting_your_text_with_markdown/)
- R Markdown
- Nextcloud?
- Gatsby
- Dropbox paper? I think there is an export to Markdown option.
- [Code snippet organizer for pros | Cacher](https://www.cacher.io/)
- [Mochi — Forget forgetting.](https://mochi.cards)
- [Foam](https://foambubble.github.io/foam/)
- [novelWriter](https://novelwriter.io)
- [Microsoft Teams](https://www.microsoft.com/en-us/microsoft-teams/group-chat-software)

## How to test an application

This is currently pretty terrible, but I copy and paste the [source of the README from my `markdown-test` repository](https://github.com/mattcone/markdown-test) into the application and see what the rendered output looks like. Something I've noticed is that different file formats (HTML/PDF/etc.) can render different output, so be sure to test and verify each of the application's export options.

## Creating a page for an application

I really need to make this easier. Sorry. It's currently a very manual process. What I do is duplicate an existing tool page and work from that. You'll need to add an icon (required) and screenshot (optional) for the application. 

Things to note:

- Check that the application's description in the YAML fits in the box on the application directory home page — you'll need to preview the site locally or check the Netlify staging link when you open the pull request.
- The table is HTML, so you can't use Markdown in the source there. Use HTML.
- You have to manually change the cell color to match the cell status (Yes/No/Partial). See existing pages.
- Keep the marketing text to a minimum and make sure it doesn't sound like an advertisement. People want to know briefly what the application does and whether or not it fits their needs. They can always visit the application's website if they want more information.

Open a pull request and I'll proofread it. If you need help, contact me! Thanks!