This repo is downstream and this wiki is for open and explorative thoughts.
Some will turn into TODO items.


demo/doc all the new QRCode class params in js and in readme.md, maybe on index

jslint and/or other static analysis

/* css hack! */
#qrcode > svg > rect[id='template'] {
        fill: green;
}


demo index.html refurbish
- file lang = en
- html5 modernize head section 
- body close tag missing
- sgv typo
- br replacement
- js brackets check
- replace demo url http://jindo.dev.naver.com/collie
with one of:
  - https://multimedia-audioguide.locandy.com/
  - https://web.dev/
  - https://github.com/locandy/qrcodejs/blob/7f107911ac45758da83795133e6fd0fbda56b2e5/qrcode.js#L515
  - https://en.wikipedia.org/wiki/QR_code
  - https://www.w3.org/WAI/standards-guidelines/

a couple of issues talked about limits length and/or overflow fixes. check to see if they are the same and include.

UTF-8 support PRs in there too. Check to see if really a problem and/or already included first.

image embed w/ module-quantic option
        (i.e., take whole modules out at a time to make room for the image)

specifiable alt tag, per https://github.com/davidshimjs/qrcodejs/pull/258 but see comment about preserving scan me via defaults

maybe same for title https://github.com/davidshimjs/qrcodejs/pull/32

a couple of android detection regex fixes, consolidate and test if possible
https://github.com/davidshimjs/qrcodejs/pull/256
https://github.com/davidshimjs/qrcodejs/pull/170

i saw somewhere something about tag and release in github being necessary for CDN auto packaging. yet this may not be desired by upstream. discuss.