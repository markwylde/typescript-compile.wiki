The following Wiki entry contains information on how to update this library when TypeScript updates.

Since the currently used version is TypeScript 1.5-alpha which is unsupported the syntax and layout of the TypeScript codebase may change at any time. This article is a best case scenario.

## Upgrading Steps
### Preparation
To prepare for development simple fork and checkout the repository:

```
git clone https://github.com/markwylde/typescript-compile typescript-compile
$ npm install
```

This will install `grunt` and the `grunt-contrib-uglify`

### Step 1: Update `typescript.ts`
Download the latest TypeScript library from github into a separate temporary folder. Note you should select the branch/tag you want. For example the `1.5-alpha` tag from https://github.com/Microsoft/TypeScript

Now copy the `./bin/typescript.js` file from the TypeScript repository into the `js` folder of `typescript-compile` repository.

### Step 2: Update the `libfile` with the minified `lib.d.ts` file
TypeScript needs to know all the command minimum decorations TypeScript uses. This file is stored in the TypeScript repository at `./bin/lib.d.ts`. Open that file and copy the contents into a JavaScript minifier that only removes comments and line breaks. I have used the one by Will Pavey at http://www.willpeavy.com/minifier/ which seems to work well.

Now you have the minified version of the `lib.d.ts` file open the `./js/typescript.compile.js` file and find the lines:
```javascript
var libfile = '/// <reference no-default-lib="true"/>\n' +
    'declare var NaN:number;...
```

Replace the line starting `declare var NaN:number;` with the `lib.d.ts` file you have just minified.

### Step 3: Run the build process
Now the TypeScript and definitions library has been updated you can now build/minify the files using grunt.

From the command line type in

    grunt build

### Step 4: Test everything is working
When this has finished you can run the `./demo/demo.html` and make sure everything is working fine in your favourite browser.

### Step 4: Share the wealth
Now that you have updated typescript-compile, we would be grateful if you could push the changes into your forked repository and then submit a pull request, so everyone else can enjoy the latest updated version.