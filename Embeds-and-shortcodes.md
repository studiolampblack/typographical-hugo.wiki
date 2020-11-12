# Adding embeds and using other shortcodes

This theme supports the following embeds and partials:

1. YouTube
2. Spotify
3. Table of contents
4. Raw HTML
5. Small-caps

These are apart from what Hugo already supports, including Instagram and Twitter.

## YouTube embed

The YouTube embed supported here is the privacy-friendly one. It does not track user behaviour until the user plays the video. To use it in the default Hugo way, use the embed like you would use the default one:

```
{{< youtube myYouTubeVidID >}}
```

To start the video at a specific time point, add the time point (in seconds) as the first argument to the shortcode:

```
{{< youtube myYouTubeVidID 128 >}}
```

To start the video at a specific time point and end it at another, add the two time points (in seconds) as the two arguments:

```
{{< youtube myYouTubeVidID 128 142 >}}
```

If you would like to start the video at the beginning and end it at a specific time point, use 0 as the first argument:

```
{{< youtube myYouTubeVidID 0 42 >}}
```

## Instagram embed

On October 24, Facebook pulled the plug on what it calls the "legacy" API, which meant that you can no more embed Instagram posts using the built-in short code. You would need to create a Facebook app and use the oEmbed capability to embed Instagram posts.

## Spotify embed

The Spotify embed is simple. This is designed to use with podcast episodes, if you are into podcasting and your podcast is available on Spotify. Use the episode ID as the argument to the shortcode:

```
spotify 1aIKOuo9dleSDqR4mnf4uJ
```

Another way to use the Spotify shortcode is specify the episode ID in the frontmatter (YAML follows):

```
title: My new blog post
spotify: 1aIKOuo9dleSDqR4mnf4uJ
```

## Table of contents

When you use subheadings in the posts, the subheadings get sluggified anchors associated with them. The TOC contains these subheadings with the anchors. You can choose to show the table of contents anywhere in the post (or choose not to show it at all, by omitting the shortcode).

To include the table of contents, use the following:

```
{{< toc >}}
```

## Raw HTML

The Markdown parser that Hugo uses, removes HTML tags from the content. If you would like to use raw HTML (say, for a specific embed like Imgur), or if you would like to include some plain HTML formatting, use the `raw` shortcode.

```
{{< raw >}}
  <div class="my-awesome-div">My awesome div.</div>
{{< /raw >}}
```

## Small-caps

The general convention in typography is to use small-caps for all-caps words longer than three characters. Like UNICEF. When reading, using small-caps for such words makes the reading experience smoother.

Typographical uses real small-caps included in the beautiful Alegreya font. For single-word small-caps, use:

```
{{< smallcaps UNICEF >}}
```

If you would like to use small-caps on a phrase, specify the phrase in quotes:

```
{{< smallcaps "ABC DEF" >}}
```

You may even choose to use small letters like `unicef`, and that will still appear in small-caps in the post:

```
{{< smallcaps unicef >}}
```

Caveat: To make it simpler to use, CSS forcefully makes these letters lowercase. Therefore, if you would like the first letter of a certain small-cap word to appear as actual capitals, leave the first letter out of the shortcode. (Use this sparingly.)

```
U{{< smallcaps NICEF >}}
```

A use case for this is when a sentence begins with an acronym.
