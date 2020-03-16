`go-git` has been hard-forked into a new organization called `go-git` and also we adopted `go modules` the new import path is:

> github.com/go-git/go-git/v5

The new version and all the future versions in v5 branch can be used as a drop-in replacement for v4. This major update was required due to the new project home at go-git org and the full adoption of go modules.

So, please replace the old import path with the new one, it's completely safe!

And you may ask what the heck was hard forked by the original author! Here is the answer:

- _Early 2015_ I ([@mcuadros](https://github.com/mcuadros)) starred go-git as a part of a proof of concept for a new company this company was [source{d}](https://www.crunchbase.com/organization/source-d-2), since then a lot of men ours from employees of source{d}, paid and personal hours were invested on creating go-git. 

  Also, during almost the during five years, more than one hundred community contributors have contributed with new functionality, bug fixing, documentation, etc.

- _Nov 2019_, source{d} entered in a technical bankrupt all the employees were fired, and the ownership of the intellectual property and other assets it's now owned by the investors.  Almost the same day this happened, some of us asked to move go-git to a new organization, to avoid a hard-fork, lose all the issues, and force all our users to change their code.

- _March 2020_, after four months of radio silence, some people: [@jfontan](https://github.com/jfontan), [@erizocosmico](https://github.com/erizocosmico), [@smola](https://github.com/smola), and [@mcuadros](https://github.com/mcuadros), has decided to do the hard fork in an independent organization to avoid future problems. 

So finally we recovered the normality in go-git. 

Thanks to all our contributors and users that make us proud of what we starred in early 2015. 