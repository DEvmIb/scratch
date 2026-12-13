# Firefox: Disable the Nova theme after version 162.0

*By [u/Infamous-Oil2305](https://www.reddit.com/user/Infamous-Oil2305/) in [r/browsers](https://www.reddit.com/r/browsers/), 4 days ago*

With version **157.0**, the new Nova theme was released to standard Firefox. Before version **162.0** you could still disable it through `about:config`:

```js
user_pref("browser.nova.enabled", false);
```

With Firefox **162.0**, this preference got locked and forced to `true`. If you don't like the Nova theme and want to revert, here is how:

## Instructions

### 1. Create two files

You need to create two files in two different locations: `autoconfig.js` and `mozilla.cfg`.

> Administrator rights are required, otherwise you can only create folders.

### 2. Create `autoconfig.js`

Open Notepad (or any editor) **as administrator** and paste:

```js
pref("general.config.filename", "mozilla.cfg");
pref("general.config.obscure_value", 0);
```

Then:

1. Click **Save as**
2. Location: `C:\Program Files\Mozilla Firefox\defaults\pref\`
3. File name: `autoconfig.js`
4. Save as type: **All files (\*.\*)**
5. Click **Save**

### 3. Create `mozilla.cfg`

Close Notepad and open it again **as administrator**. This time paste:

```js
// IMPORTANT: start your code on the 2nd line

lockPref("browser.nova.enabled", false);
```

Then:

1. Click **Save as**
2. Location: `C:\Program Files\Mozilla Firefox\`
3. File name: `mozilla.cfg`
4. Save as type: **All files (\*.\*)**
5. Click **Save**

### 4. Restart Firefox

After the restart, the Nova theme should be gone.
