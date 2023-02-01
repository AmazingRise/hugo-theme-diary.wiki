## Archive Page

Archive Page is called `section` in Hugo.

For example, if your posts were created under `content/posts/`, then `posts` will become a section.

Hugo will generate an archive page for `posts`. You can navigate to `http://your-site/posts` to view it.

To add the link on the sidebar, edit `config.toml` and type these into it:

```toml
[[menu.main]]
url = "/posts"
name = "Archive"
weight = 1
```

## Categories and Tags

To enable categories, add these into `config.toml`:

```toml
[taxonomies]
   category = "categories"
```

Similarly, to enable tagging:

```toml
[taxonomies]
   tag = "tags"
```

... or both:

```toml
[taxonomies]
   category = "categories"
   tag = "tags"
```

To add these into the sidebar:

```toml
[[menu.main]]
url = "/categories"
name = "Categories"
weight = 3

[[menu.main]]
url = "/tags"
name = "Tags"
weight = 2
```