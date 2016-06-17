This table displays the recommended style guide and lint tool to be used for each languages supported in the Google Cloud Platform samples organization.

| Language   | Style Guide                      | Lint Tool           
| ---------- | -------------------------------- | ---------------------
| Python     | [PEP 8][python-style]            | [flake8][python-lint]
| Ruby       | [rubyguide][ruby-style]          | [rubocop][ruby-lint]
| PHP        | [PSR2][psr2] and [PSR4][psr4]    | [PHP CS Fixer][php-lint]
| Java       | [Google Style Guide][java-style] | [Checkstyle][java-lint]
| Javascript | [Google Style Guide][js-style]   | [JSHint][js-lint]
| Go         | [gofmt][go-style]                | [golint][go-lint]
| C#         | [framework code style][cs-style] | [codeformatter][cs-lint]

[python-style]: http://www.python.org/dev/peps/pep-0008/
[python-lint]: https://pypi.python.org/pypi/flake8
[tox]: https://pypi.python.org/pypi/tox
[ruby-style]: http://www.caliban.org/ruby/rubyguide.shtml
[ruby-lint]: https://github.com/bbatsov/rubocop
[psr2]: https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md
[psr4]: http://www.php-fig.org/psr/psr-4/
[php-lint]: https://github.com/FriendsOfPHP/PHP-CS-Fixer
[phpunit]: https://phpunit.de/
[java-style]: https://google.github.io/styleguide/javaguide.html
[java-lint]: http://www.vogella.com/articles/Checkstyle/article.html
[js-style]: http://google.github.io/styleguide/javascriptguide.xml
[js-lint]: http://jshint.com/
[go-style]: http://golang.org/cmd/gofmt/
[go-lint]: https://github.com/golang/lint
[cs-style]: https://github.com/dotnet/corefx/blob/master/Documentation/coding-guidelines/coding-style.md
[cs-lint]: https://g3doc.corp.google.com/devrel/cloud/g3doc/programs-engineering/subgroups/CSharpDotNet/policy.md?cl=107960528#code-style