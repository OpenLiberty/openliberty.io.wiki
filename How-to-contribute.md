When working on a new issue there is a process that we follow in order to get the changes onto https://openliberty.io/.

1. Make sure you have your environment setup already. If you haven't already, please follow https://github.com/OpenLiberty/openliberty.io/wiki/Setting-up-local-website-development 
2. Check out the development branch from https://github.com/OpenLiberty/openliberty.io/tree/development 
3. Create a branch off of development with a useful name based on what you are fixing/implementing. While on the development branch, run the command `git checkout -b <branch_name>`.
4. Make the required changes to address the issue you are working on.
5. When you have tested the changes locally and are ready to deliver, add the files to your git staging environment using `git add <path_to_file>.
6. When all of the files you changed are added, run `git commit -m "<insert_your_commit_message_here>"` using a useful commit message for what you changed.
7. Push your changes to the https://github.com/OpenLiberty/openliberty.io  repo. If you need more help on how to push to a remote see https://help.github.com/en/articles/pushing-commits-to-a-remote-repository.
8. Make a pull request from your branch into development.
9. Assign a suggested reviewer to code review your code. If you are unsure who should review your code, leave the reviewer field blank and someone from the website team will review your pull request when they see it.
10. If the reviewer requests changes, please make them on your local branch and test the changes. When ready, add the changes, commit them, and push the changes to the remote.
11. When the code reviewer approves your changes, they will merge your code into development and after 20 minutes test your changes visually on https://dev-openlibertyio.mybluemix.net/ to make sure they are visually correct.
