# git-credential-env wiki



## background

https://git-scm.com/docs/git-credential

https://www.kernel.org/pub/software/scm/git/docs/technical/api-credentials.html

`git-credential-env` is a very small command-line tool to use as a Git credential helper.

From the [Git website](https://git-scm.com/docs/gitcredentials):

> Credential helpers...are external programs from which Git can request both usernames and passwords; they typically interface with secure storage provided by the OS or other programs.

`git-credential-env` is designed to act as a Git credential helper for Git HTTP basic authentication.  It sources the `username` and `password` from environment variables specified as arguments.

Git credential helpers are registered like this:

```bash
git config --global credential.helper some-helper-to-register
```

Git credential helpers usually support `get`, `store`, and `erase` operations.  `git-credential-env` only supports the `get` operation.



## behavior

Assuming that the following environment variables are defined:
```bash
GIT_USER=foo
GIT_PASS=bar
```

the following command:
```bash
git-credential-env get --username=GIT_USER --password=GIT_PASS
```

will output:
```text
username=foo
password=bar
```

The above output is what the Git credential API expects for a set of HTTP basic authentication credentials.  It will attempt to authenticate using those credentials when performing actions on a Git remote.

If `--username` and/or `--password` is not specified, they will be returned as nothing:
```bash
GIT_USER=foo
git-credential-env get --username=GIT_USER
```

The git username will be `foo` and the password will be unset, i.e. `git-credential-env` will return:

```
username=foo
password=
```

However, if `--username` and/or `--password` is specified but undefined as an environment variable, `git-credential-env` will exit with status code `1` without writing anything to stdout:

```bash
GIT_USER=foo
git-credential-env get --username=SOME_UNSET_ENVIRONMENT_VAR
```

will output nothing, and the exit status code will be `1`.



## usage

To install and register **locally**:
```bash
GIT_USER=foo
GIT_PASS=bar
npm install git-credential-env
git config --global credential.helper "$PWD/node_modules/.bin/git-credential-env --username=GIT_USER --password=GIT_PASS"
```

To install and register **globally**:
```bash
GIT_USER=foo
GIT_PASS=bar
npm install -g git-credential-env
git config --global credential.helper "env --username=GIT_USER --password=GIT_PASS"
```

Notice how in the global example, we can omit the `git-credential-` prefix.  This is because Git automatically searches the `$PATH` for any available commands stating with `git-credential-`, and allows you to specify those helpers them without the prefix.



## alternate method

You can accomplish the same behavior by using an inline bash function:

```bash
GIT_USER=foo
GIT_PASS=bar
git config --global credential.helper "!f() { echo \"username=${GIT_USER}\\npassword=${GIT_PASS}\"; }; f"
```

But where's the fun in that?
