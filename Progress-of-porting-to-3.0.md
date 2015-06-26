# Plugins

Name        | Status           | Description | To-do
| ------------- |:-------------:| -----:| -----:
[Core](#core) | To-do | The Croogo core | Components, behaviors
Settings | To-do | The Croogo settings plugin | Components, behaviors

## Notes about renaming Croogo/Croogo to Croogo/Core

### Prepare repository

- Get https://github.com/dflydev/git-subsplit and put `git-subsplit.sh` in `~/bin/git-subsplit` (750)
- Get a fresh clone of https://github.com/rchavik/croogo in a separate directory (not in your usual working directory)
- Add `upstream` remote, then fetch
- Rebase rchavik/3.0 to upstream/3.0
- Modify `GITHUB_ROOT` variable in the `Makefile` to point to an existing but empty local directory
- Run `make prepare-repo` to create a set of bare repositories to hold the split core repos
- Run `git subsplit init .` at the root of the croogo clone
- Run `rename-core-plugin.sh`

### Testing composer installation process

- Clone https://github.com/cakephp/app
- Apply the following patch after modifying the "repositories" key with the proper path

```diff
diff --git a/composer.json b/composer.json
index f516e05..bb9b975 100644
--- a/composer.json
+++ b/composer.json
@@ -9,8 +9,29 @@
         "cakephp/cakephp": "~3.0",
         "mobiledetect/mobiledetectlib": "2.*",
         "cakephp/migrations": "~1.0",
-        "cakephp/plugin-installer": "*"
+        "cakephp/plugin-installer": "*",
+        "croogo/core": "3.0.x-dev"
     },
+	"min-stability": "dev",
+	"repositories": [
+		{ "type": "vcs", "url": "file:///home/rachman/work/repo/croogo/acl" },
+		{ "type": "vcs", "url": "file:///home/rachman/work/repo/croogo/blocks" },
+		{ "type": "vcs", "url": "file:///home/rachman/work/repo/croogo/comments" },
+		{ "type": "vcs", "url": "file:///home/rachman/work/repo/croogo/contacts" },
+		{ "type": "vcs", "url": "file:///home/rachman/work/repo/croogo/core" },
+		{ "type": "vcs", "url": "file:///home/rachman/work/repo/croogo/example" },
+		{ "type": "vcs", "url": "file:///home/rachman/work/repo/croogo/extensions" },
+		{ "type": "vcs", "url": "file:///home/rachman/work/repo/croogo/filemanager" },
+		{ "type": "vcs", "url": "file:///home/rachman/work/repo/croogo/install" },
+		{ "type": "vcs", "url": "file:///home/rachman/work/repo/croogo/menus" },
+		{ "type": "vcs", "url": "file:///home/rachman/work/repo/croogo/meta" },
+		{ "type": "vcs", "url": "file:///home/rachman/work/repo/croogo/nodes" },
+		{ "type": "vcs", "url": "file:///home/rachman/work/repo/croogo/settings" },
+		{ "type": "vcs", "url": "file:///home/rachman/work/repo/croogo/taxonomy" },
+		{ "type": "vcs", "url": "file:///home/rachman/work/repo/croogo/translate" },
+		{ "type": "vcs", "url": "file:///home/rachman/work/repo/croogo/users" },
+		{ "type": "vcs", "url": "file:///home/rachman/work/repo/croogo/wysiwyg" }
+	],
     "require-dev": {
         "psy/psysh": "@stable",
         "cakephp/debug_kit": "~3.0",
```

- Run `composer install`

# Core

Name | Status | Description
--- | :---: | ---:
Controllers | None | 
Tables | None | 
Components | To-do | 
Behaviors | To-do | 

## Components

Name | Status | Description
--- | :---: | ---:
AkismetComponent | To-do | 
BaseApiComponent | To-do | 
BulkProcessComponent | To-do | 
CroogoComponent | To-do | 
RecaptchaComponent | To-do | 

## Behaviors

Name | Status | Description
--- | :---: | ---:
AliasableBehavior | To-do | 
BulkProcessBehavior | To-do | 
CachedBehavior | To-do | 
CopyableBehavior | To-do | 
CroogoAclBehavior | To-do | 
EncoderBehavior | To-do | 
OrderedBehavior | To-do | 
ParamsBehavior | To-do | 
PublishableBehavior | To-do | 
TrackableBehavior | To-do | 
UrlBehavior | To-do | 

# Menus

## Controllers

Name | Status | Description
--- | :---: | ---:
MenusController | To-do | 
LinksController | To-do | 

## Tables

Name | Status | Description
--- | :---: | ---:
MenusTable | To-do | 
LinksTable | To-do | 

