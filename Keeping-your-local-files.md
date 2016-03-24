Sometimes, one likes to keep their own versions of configuration files. This typically includes files like `config/database.yml`, `config/secrets.yml` and `.env`.

There are three ways to accomplish this.

### Using `git`

    git update-index --skip-worktree path/of/my/file/to.skip

The file won't be added in any commit, but upstream changes will be merged in as if it was tracking separately. For a generic file, it's the best way to keep your local copy without any specific support from upstream.

### Using environment variables

This strategy requires that the file already supports them (so it reads a value from `ENV` and possibly a default from the file itself). This is the preferred way for files like `config/secrets.yml` which are supposed to be built by environment variables from the start:

    # config/secrets.yml
    # 
    development:
      secret_key_base: <%= ENV.fetch("SECRET_TOKEN", "somedefaulttokenthatcanonlybeusedlocally") %>

In this case, setting the `SECRET_TOKEN` variable will override the default.

Mixing in YAML and ERB is supported by Rails, but it's sort of abusing both languages. In any case it's quite standard to have YAML files with embedded ERB, so there it goes.

As we are using the `dotenv` gem, one cam simply set their ENV variable there, with one caveat: Rails is started just before loading that file, so the variable might not be loaded yet at the right time. This is the case of variables used in the `config/database.yml` file, which is loaded and parsed before the `.env`, so for instance `DATABASE_USER` cannot be set up in the `.env` file.

### Special files that can be skipped

The last way can be used when the app already expects the file to be skipped under certain conditions.

The typical example is that Rails will completely skip any `config/database.yml` when it finds `DATABASE_URL` in the environment.
