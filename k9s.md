# k9s
[k9s](https://k9scli.io/) is a fast, terminal based UI to interact with your Kubernetes clusters.

## Workflow & Navigation

If you running k9s for the first time you should see something similar to this:

-- add image

You can switch k8s resources by just typing `:` and then the name of a resource, eg.  
`pod`  
`configmap`  
`namespace`  
`secrets`
etc.

> Show all Aliases via `ctrl-a`

Searching is possible by typing `/` and then a search string.  
**Example**:

-- add image

> If you’re inside a **search** or **resource** bar you can always get out by hitting **ESC**.  
Exit k9s via `ctrl-z`

k9s will show you a menu for eg. opening a _shell_, your local _editor_ or _killing_ a pod (if you’re in pods resources:

-- add image

`s` for shell  
`l` for logs  
`e` for edit (with [your favourite editor](https://neovim.io/ "https://neovim.io/"))

etc.

### Selecting

You can select/deselect multiple rows by hitting `Space` - Marking one row, picking the last row, and pressing `ctrl+space` will select the whole range.

### Error Zoom

“show me all resources in an error state”  
`ctrl-z`

## Help

Typing `?` will show you a overview:

-- add image

for _general_, _navigation_ and _resource_ specific commands.

# Additional

## Popeye

Buildin [Popeye](https://popeyecli.io/ "https://popeyecli.io/") (sanitizer) via `:pop` or `:popeye` (will take a few seconds to load)

**Example**:

-- add image

## XRay

XRay via `:xray RESOURCE` RESOURCE could be

`po`  
`svc`  
`dp`  
`rs`  
`sts`  
`ds`

**Example**:

-- add image

## Pulses

Via `:pu` or `:pulses` (will take a few seconds to load)

**Example**:

-- add image

## Skins

Add more color to your life!  
See:

https://k9scli.io/topics/skins/

https://github.com/derailed/k9s/tree/master/skins

## Plugins

https://github.com/derailed/k9s/tree/master/plugins
