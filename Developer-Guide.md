# The Developer Guide

This is a guide for all members of Unicorn. It contains all the knowledge and conventions needed to make the magic flow

## Development Environment

In Unicorn, we are using Ruby 2.4 with the following gems:

- Rails 5.1.4
- Bundler 1.16.0
- Rubocop

In addition, we're using the followings databases:

- MongoDB 3.4.9
- PostgreSQL 9.6.5
- Redis 4

For Git, we're using HubFlow (more in [workflow section](#workflow)). You can download it [here](https://datasift.github.io/gitflow/TheHubFlowTools.html)

## Repositories

There're two main repositories for this project: [_Unicorn_](https://github.com/EtherCorp/u_project/) and [_Medical connection_](https://github.com/EtherCorp/u_medical_connection/). In addition, there's a third repository called [_Faker_](https://github.com/EtherCorp/u_fake_center)

- _Unicorn_ contains our system. It has control over all aspects of the application, from databases to the data visualization. All his services are exposed through an API but it also has a embedded "front-end" server
- In contrast with _Unicorn_, _Medical connection_ doesn't interact with the users, it interacts with medical centers. The main purpose of _Medical connection_ is collect data from those medical centers, translate it and then send it to _Unicorn_ in a normalized form. Although this job is very simple, it's the most critical part of the system, because it must be always available and no data can be lost.
- _Faker_ is a script that works as a medical center, sending data to the _Medical center's API_. It's used for testing purposes.

### Structure

The projects inside each repository have the default structure of a Ruby on Rails project. All the classes and modules related to Rails and Gradle (API helper) are inside the `/app/` folder, and all the custom classes and modules, used for the business logic are placed in `/lib/`.

## Workflow

### Gitflow

We're using a branching model called gitflow, and using a tool for git named HubFlow. The main commands of this tool are [here](https://danielkummer.github.io/git-flow-cheatsheet/) and [here](https://gist.github.com/kjunggithub/8330157)

So, let's work

- First we have to clone any repository in our machine, for this use `git clone <repo>`
  - `git clone https://github.com/EtherCorp/u_project.git unicorn`
  - `git clone https://github.com/EtherCorp/u_medical_connection.git medical_connection`
  - `git clone https://github.com/EtherCorp/u_fake_center.git faker`
- Initialize gitflow
  - `git hf init`
- Have fun

Mini cheatsheet

- If you want to work in a feature
  - `git hf feature start <feature name>`
- If you want to work in another branch
  - `git stash`
  - `git checkout <branch name>`
  - work
  - `git checkout <original branch>`
  - `git stash pop`

Now the real workflow:

- When you sit on your desk, open the project and want to start working:
  - `git hf update`
  - `git hf pull` (just to be sure)
  - `git merge develop`
- Then work as usual
  - Commit your changes...
    - `git add .`
    - `git commit`
    - or the shortcut: `git commit -a` (just if you didn't added any new file)
  - ...Push to origin
    - `git hf push`
- Done, and ready to request a pull
- After your pull request has been approved and merged, delete the feature branch
  - `git hf feature finish <branch name>`

### Pull requests

When you want to everyone to look at your progress (and beautiful code, of course), you have to do a pull request (PR)

- Go to the repository page in [GitHub](https://github.com/EtherCorp/)
- Open the "_Pull Request_" tab, and click the "_New pull request_" button
- Select the `develop` branch as _base_, and your feature branch as _compare_
- Set a representative title to the PR
  - If the branch is not ready to be merged into develop, start the title with `WIP:` . It means _Work in Progress_ and warns that you shouldn't merge the PR yet
- Describe as good as you can the changes you have made in the branch
- Add `EtherCorp/unicorn` as a reviewer, you can also add `monodeth` and `dochoaj`
- Click the "_Create pull request_" button
- Notify the pull request in Unicorn's slack channel

If you see any pull request open, it's your duty review it. Do it!

- Do in-line comments instead a full general review. It's faster when you know what to change.
- Notify you review in Unicorn's slack channel

## How to code

We want to deliver clean, readable and modular code. So, when you code, follow some _clean code_ practices. You can read about Clean Code [here](https://www.butterfly.com.au/blog/website-development/clean-high-quality-code-a-guide-on-how-to-become-a-better-programmer), [here](https://code.tutsplus.com/tutorials/top-15-best-practices-for-writing-super-readable-code--net-8118) and [here](https://webdevstudios.com/2015/04/09/fundamentals-writing-clean-code/)

Also, follow Rubocop advise as often as you can!

One of the causes of rejected PRs, and maybe the most frequent, is smelly code. Please, take time to design and write clean code