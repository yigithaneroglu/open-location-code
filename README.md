# Open Location Code

Google's [Open Location Code](https://github.com/google/open-location-code) (Plus Codes) JavaScript library, unmodified, with TypeScript types. Not an official Google package.

## Install

```sh
npm install @yigithaneroglu/open-location-code
```

## Use

```ts
import olc from "@yigithaneroglu/open-location-code";

olc.encode(47.365562, 8.524813);           // "8FVC9G8F+6W"
olc.decode("8FVC9G8F+6W").latitudeCenter;  // 47.3655625 (approximately)
```

## Updates

New versions are published automatically: CI checks weekly for changes to Google's file. The middle number of the version is when Google last changed it, in UTC: `1.YYYYMMDDHHMM.0`.
