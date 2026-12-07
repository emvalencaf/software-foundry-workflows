# software-foundry-workflows

The reusable GitHub Actions workflows of a software factory: the Tasks that a repository
calls with `uses: emvalencaf/software-foundry-workflows/.github/workflows/<task>.yml@v1`.

This repository is a mirror. It holds only the workflow files, copied from a private
repository at each release, and a pull request here is not taken. What the workflows run
(scripts, prompts, skills) is checked out from that private repository when a Task starts.
