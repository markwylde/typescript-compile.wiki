The following Wiki entry contains information on how to update this library when TypeScript updates.

Since the currently used version is TypeScript 1.5-alpha which is unsupported the syntax and layout of the TypeScript codebase may change at any time. This article is a best case scenario.

# Upgrading Steps
## Preparation
To prepare for development simple fork and checkout the repository:

```
git clone https://github.com/markwylde/typescript-compile typescript-compile
$ npm install
```

This will install `grunt` and the `grunt-contrib-uglify`

## Step 1: Update `typescript.ts`
Download the latest TypeScript library from github. Note you should select the branch/tag you want. For example the `1.5-alpha` tag.

https://github.com/Microsoft/TypeScript

## Step 2: Update the `libfile` with the minified `lib.d.ts` file

## Step 3: Run the build process

