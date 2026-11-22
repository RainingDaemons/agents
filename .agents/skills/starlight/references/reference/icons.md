---
title: Icons Reference
description: An overview of all the icons available in Starlight.
---

Starlight provides a set of built-in icons that you can display in your content using the `<Icon>` component.

## Use icons

Icons can be displayed using the [`<Icon>`](/components/icons/) component.
They are also often used in other components, such as [cards](/components/cards/) or settings like [hero actions](/reference/frontmatter/#hero).

## `StarlightIcon` type

Use the `StarlightIcon` TypeScript type to reference the names of [Starlight’s built-in icons](#all-icons).

```ts {2} /icon: (StarlightIcon)/
// src/icon.ts
import type { StarlightIcon } from '@astrojs/starlight/types';

function getIconLabel(icon: StarlightIcon) {
	// …
}
```

## All icons

A list of all available icons is shown below with their associated names. Click an icon to copy its name to your clipboard.

import IconsList from '~/components/icons-list.astro';

<IconsList labels={{ copied: 'Copied!' }} />

---

<!-- Generated appendix: the published page renders these lists with the IconsList component, so
     the names are extracted from the Starlight source to keep this file self-contained.
     Source: packages/starlight/src/components-internals/Icons.ts and
     packages/starlight/src/user-components/file-tree-icons.ts -->

## Appendix: all icon names

### Built-in icon names

```text
up-caret
down-caret
right-caret
left-caret
up-arrow
down-arrow
right-arrow
left-arrow
bars
translate
pencil
pen
document
add-document
setting
link
link-alt
external
download
cloud-download
moon
sun
clock
laptop
desktop
mobile-android
window
database
server
code-branch
open-book
notes
information
magnifier
forward-slash
close
error
warning
approve-check-circle
approve-check
question-circle
question
rocket
star
puzzle
list-format
analytics
random
padlock
comment
comment-alt
heart
github
gitlab
bitbucket
forgejo
codePen
farcaster
discord
fluxer
gitter
twitter
x.com
mastodon
codeberg
youtube
threads
linkedin
twitch
azureDevOps
microsoftTeams
instagram
stackOverflow
telegram
whatsApp
rss
facebook
email
phone
reddit
patreon
signal
slack
matrix
hackerOne
openCollective
blueSky
discourse
zulip
pinterest
tiktok
goodreads
hypothesis
astro
solidjs
alpine
pnpm
biome
bun
mdx
apple
linux
homebrew
nix
starlight
pkl
node
cloudflare
vercel
netlify
deno
jsr
nostr
backstage
confluence
jira
storybook
vscode
jetbrains
zed
vim
figma
sketch
npm
npmx
sourcehut
substack
chrome
edge
firefox
safari
```

### File icon names (used by the `FileTree` component)

```text
seti:folder
seti:bsl
seti:mdo
seti:salesforce
seti:asm
seti:bicep
seti:bazel
seti:c
seti:c-sharp
seti:html
seti:cpp
seti:clojure
seti:coldfusion
seti:coffee
seti:config
seti:crystal
seti:crystal_embedded
seti:json
seti:css
seti:csv
seti:xls
seti:cu
seti:cake
seti:cake_php
seti:d
seti:word
seti:elixir
seti:elixir_script
seti:hex
seti:elm
seti:favicon
seti:f-sharp
seti:git
seti:go
seti:godot
seti:gradle
seti:grails
seti:graphql
seti:hacklang
seti:haml
seti:mustache
seti:haskell
seti:haxe
seti:jade
seti:java
seti:javascript
seti:jinja
seti:julia
seti:karma
seti:kotlin
seti:dart
seti:liquid
seti:livescript
seti:lua
seti:markdown
seti:argdown
seti:info
seti:clock
seti:maven
seti:nim
seti:github
seti:notebook
seti:nunjucks
seti:npm
seti:ocaml
seti:odata
seti:perl
seti:php
seti:pipeline
seti:pddl
seti:plan
seti:happenings
seti:powershell
seti:prisma
seti:pug
seti:puppet
seti:purescript
seti:python
seti:react
seti:rescript
seti:R
seti:ruby
seti:rust
seti:sass
seti:spring
seti:slim
seti:smarty
seti:sbt
seti:scala
seti:ethereum
seti:stylus
seti:svelte
seti:swift
seti:db
seti:terraform
seti:tex
seti:default
seti:twig
seti:typescript
seti:tsconfig
seti:vala
seti:vite
seti:vue
seti:wasm
seti:wat
seti:xml
seti:yml
seti:prolog
seti:zig
seti:zip
seti:wgt
seti:illustrator
seti:photoshop
seti:pdf
seti:font
seti:image
seti:svg
seti:sublime
seti:code-search
seti:shell
seti:video
seti:audio
seti:windows
seti:jenkins
seti:babel
seti:bower
seti:docker
seti:code-climate
seti:eslint
seti:firebase
seti:firefox
seti:gitlab
seti:grunt
seti:gulp
seti:ionic
seti:platformio
seti:rollup
seti:stylelint
seti:yarn
seti:webpack
seti:lock
seti:license
seti:makefile
seti:heroku
seti:todo
seti:ignored
```
