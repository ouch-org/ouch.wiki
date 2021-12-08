TODO: add info here.

If you are using a Text To Speech software, you should set the ACCESSIBLE environment variable before running Ouch.

Ouch will detect it and display a less polluting amount of text.

There are some different ways of doing so.

## Setting it directly in the current shell session:

Type before running Ouch:

```sh
ACCESSIBLE=1
```

The value 1 is just an example, but it can be set to anything else.

To unset it:

```sh
ACCESSIBLE=
```

This is interpreted as the same as an empty string.

# In your shell's file

```sh
[ -f "~/.bashrc" ] && echo "export ACCESSIBLE=1" >> ~/.bashrc
[ -f "~/.zshrc" ] && echo "export ACCESSIBLE=1" >> ~/.zshrc
```