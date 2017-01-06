Good news everybody, we're on NPM.
```
npm install alsatian
```

## Use with JavaScript

If you're using JavaScript, no worries you can still use Alsatian with Babel. Currently there is no official support for decorators (see [babel issue](https://github.com/babel/babel#2645)) but you can use a plugin!

Add `transform-decorators-legacy` plugin

```
npm install babel-plugin-transform-decorators-legacy --save-dev
```

Then update your `.babelrc`

```
{
  ...
  "plugins": ["transform-decorators-legacy"]
  ...
}
```

You should now be able to use Alsatian decorators as in all the examples below, Hooray!
