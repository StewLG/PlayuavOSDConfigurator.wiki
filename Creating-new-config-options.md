The application data format is defined in `src/utils/eeprom.js` (`const eepromMapping` :59 and on)

For the configuration Components get their data when being rendered in `ParametersModule` in `src/config/ParametersModule.js` (`render()` :44 and on) and extracted from the eeprom data using `_props(name)` (:21 and on).

So to add a new config module you will have to add the data to `src/utils/eeprom.js` e.g. ```
  { path: ['summary', 'baudRate'] },
  { path: ['summary', 'fcType'] },
```
The data get's parsed from the eeprom in order, so if you add two new fields they will be the next bytes read from the eeprom.

when adding a new top level entry (`summary`) you currently have to add it to `skeletonParameters` (:420 and on) too, in this case it would be `summary: {},`

After adding the component in `src/config/settings/{name}.js` and importing and reexporting it in `src/config/settings/index.js` you can add it to the `ParametersModule`, e.g. ```
<Settings.Summary
  parameters={this._props('summary')}
  {...this._actions()}
/>
```

Now you should be able to use them defined data in your component