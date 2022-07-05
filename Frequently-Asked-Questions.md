💬 Feel free to [start a discussion](https://github.com/RinkAttendant6/invisible-message-generator/discussions) if you have any questions you'd like to see here, or if you have more details to contribute to the existing content!

# Credits

I developed the tool in mid-2022, though what it does is not a novel concept. The inspiration for this tool comes from this blog post that I read back in summer 2017: [Hidden messages in JavaScript property names](https://www.stefanjudis.com/blog/hidden-messages-in-javascript-property-names/).

Recently I came across a [zero-width URL shortener](https://zws.im/) which reminded me of the above article, and so I worked on developing a tool to generate such "invisible" strings.

# Technical questions

## 🔡 Relevant concepts

* Bytes, and general understanding of how computers represent data
* Character
* Character set
* Code point
* Code unit
* Hexadecimal
* Plane (in Unicode)
* Surrogate pair
* Unicode
* UTF-16

## ➡️ How does it work?

Each character in the message is shifted 917504 code points ahead. In hexadecimal, it is `0xE0000` code points (The `0x` prefix indicates hexadecimal numbers).

For example: The capital letter F is at code point `0x46`. This tool transforms it to `0xE0046`.

## 🙀 This is already too technical. What is hexadecimal? What is a code point?

Take some time to read and understand the first two sections of this article, then come back to this page.

[What every JavaScript developer should know about Unicode](https://dmitripavlutin.com/what-every-javascript-developer-should-know-about-unicode/)

If you're a JavaScript developer, I strongly recommend reading the entire article.

## ↔️ What text can be encoded? (input/output ranges)

### Input

* Smallest input character: Start of Heading control character `0x1`
   * Realistically, the most common smallest input character is a horizontal tab (`0x9`)
* Largest input character: `Ͽ` (Greek Capital Reversed Dotted Lunate Sigma Symbol) - `0x3FF`

### Output

* Smallest output character: `0xE0001` (represented by surrogate pair `0xDB40 0xDC01`)
* Largest output character: `0xE03FF` (represented by surrogate pair `0xDB40 0xDFFF`)

## 🤔 What is special about the `0xE0001` to `0xE03FF` range?

These characters are non-visible.

This range falls into Plane 14, or the [Supplementary Special-Purpose Plane](https://en.wikipedia.org/wiki/Plane_(Unicode)#Supplementary_Special-purpose_Plane). Within this plane, there are two defined blocks:

* [Tags](https://en.wikipedia.org/wiki/Tags_(Unicode_block)): `0xE0000` to `0xE007F`
* [Variation Selectors Supplement](https://en.wikipedia.org/wiki/Variation_Selectors_Supplement): `0xE0100` to `0xE01EF`

All of the allocated characters in these ranges are intended to modify a visible character that precede it, though since there are no visible characters in the output, they are not visible.

The remaining section, `0xE01F0` to `0xE03FF` is actually unallocated as of Unicode 14.0. The tool may stop working correctly in the future if visible characters are allocated to these code points.

## 🤔 The source code adds `0xDC00` to each character though, not `0xE0000`?

In Unicode, anything beyond Plane 0 (the [Basic Multilingual Plane](https://en.wikipedia.org/wiki/Plane_(Unicode)#Basic_Multilingual_Plane)) is encoded using **surrogate pairs**. This includes all characters greater than or equal to `0x10000`.

### Examples

| Character | Code point | Surrogate pair representation
|-----------|------------|-------------------------------
| 𝄞         | `0x1D11E`  | `0xD834 0xDD1E`
| 😹       | `0x1F639`   | `0xD83D 0xDE39`
|           | `0xE0046`  | `0xDB40 0xDC46`

[There is a formula to calculate this.](https://www.unicode.org/faq/utf_bom.html#utf16-4)

## ⏩ Can this support some other range of 1023 characters than `0x1` through `0x3FF`?

Theoretically, yes. The encode and decode functions would need to change appropriately to shift the input to the desired range of `0xE0000` - `0xE03FF`.

Since the most common characters fall within the first 1023 characters, that is supported by the default implementation.

## 🔀 Can this support a non-contiguous range of 1023 characters?

Theoretically, yes. The encode and decode functions would need to be more elaborate, and must meet the [bijective property](https://en.wikipedia.org/wiki/Bijection,_injection_and_surjection) with an input range containing less than or equal to 1023 unique integers with an output in the desired range.

If you have such a need, it could be a fun exercise to implement such a function.

## ↗️ Can this support a range larger than 1023 characters?

Theoretically, yes. This would require further investigation on what other code points can be used as output. For example, the [ZWNJ character](https://en.wikipedia.org/wiki/Zero-width_non-joiner) (`0x200C`) could be considered an acceptable output.

Again this would require an elaborate implementation of the encode and decode functions to map the possible input characters to an acceptable output character.

## ✔️ Is the output string a valid UTF-16 string?

Yes, since there are no unpaired (lone) surrogates or invalid surrogate pairs.

## ❔ Does this matter if my application uses UTF-8/something not UTF-16?

Strings are represented as UTF-16 internally in JavaScript, regardless of the encoding of the file itself.

## 🌈 Can this be done for strings in other languages than JavaScript (and JavaScript-based languages)?

I suppose it's doable in any language that supports UTF-16 encoded strings, such as Java, though I haven't attempted implementation in other languages.

## 📚 Any more suggested articles?

Here is the full list of relevant articles that I recommend reading:

* https://dmitripavlutin.com/what-every-javascript-developer-should-know-about-unicode/
* https://www.stefanjudis.com/blog/hidden-messages-in-javascript-property-names/
* https://www.joelonsoftware.com/2003/10/08/the-absolute-minimum-every-software-developer-absolutely-positively-must-know-about-unicode-and-character-sets-no-excuses/
* https://mathiasbynens.be/notes/javascript-unicode
* https://mathiasbynens.be/notes/javascript-encoding
* https://certitude.consulting/blog/en/invisible-backdoor/ (also see next section of questions)

Developing this tool has definitely allowed me to learn a lot about Unicode at a fairly extensive level.

# Security-specific questions

## 🔑 Is it safe to store passwords/API keys/credentials in my source code using these invisible strings?

**NO.** This is not encryption. I suppose we can call this ROT917504 encoding (did I just invent that?)

[Never commit passwords/secrets to source control.](https://security.stackexchange.com/q/191590/28137)

Acceptable ways of storing secrets will vary based on your security requirements. My recommendation? [Use a vault.](https://www.vaultproject.io/)

## 👿 Can this tool be used to generate malicious code?

Of course. And likewise, pencils, cars, and steak knives can also be weaponized. But they also have non-malicious purposes.

## 👿 Can the invisible message be somewhere that's not a string?

Yes, though not with this particular algorithm.

You probably want to avoid any sort of quotes if you are trying to bypass a WAF/XSS/security filter (for testing purposes only, I hope). The original article that inspired this tool contained the hidden message in an object property, no strings required. The range of input may vary.

Read more about it in this blog post: [Hidden messages in JavaScript property names](https://www.stefanjudis.com/blog/hidden-messages-in-javascript-property-names/)

## 🙈 Can variable/function names be invisible in JavaScript?

Yes, `0x3164` (Hangul Filler) is a perfectly valid identifier in JavaScript: <https://mothereff.in/js-variables#%E3%85%A4>

You may also be interested in reading this article: [The Invisible JavaScript Backdoor](https://certitude.consulting/blog/en/invisible-backdoor/)

## 📋 Does this make it unsafe to copy and paste code samples from the Internet?

As mentioned previously, this isn't something new. You should always verify what you copy from the Internet.

## 🛡️ But it's hard to verify code when it's invisible. Can these strings be detected more easily?

Use an editor or IDE that highlights strange Unicode characters. For example, [Visual Studio Code v1.63 (released November 2021) added the feature](https://code.visualstudio.com/updates/v1_63#_unicode-highlighting):

![Visual Studio Code window showing non-visible Unicode characters highlighted](https://user-images.githubusercontent.com/351158/177262000-dd22b809-4b18-44ce-99e6-b3ef74149fa1.png)

Sublime Text users can try the [Gremlins plugin](https://github.com/redoPop/SublimeGremlins), though I have personally never used it.

## 🐈 Do the characters show up when using `cat` (or `less`, `head`, `tail`, etc.) in the console?

That depends on your terminal's configuration. On Windows Terminal, the characters show up as squares (unknown characters) for me.

## 💾 Are you collecting the messages entered in this tool?

No. Everything happens on the client-side (in your browser). Once the page is loaded, it does not require network connection to work.

There are no network requests that transmit your input data. You can inspect the Network panel in the browser to verify this. You can also inspect the source code.