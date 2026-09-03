# Sign Text Formatting

This page is for **Sign** Text Formatting. For **Speakers**, go to [Speaker Text Formatting](Speaker_Text_Formatting).

### About

Rich text tags are similar to XML/HTML tags where you must include both an opening and closing tag around the text. These allow you to change the font style, type, color, and more, and allow for more diverse and interesting [Signs](Sign) on your plot.

### Tags List[1]

**Italics:** `**&lt;i&gt;**Lorem Ipsum**&lt;/i&gt;**` | Makes text within the tags _Italic_.

**Fonts: `&lt;font Oswald&gt;`**`Lorem Ipsum**&lt;/font&gt;**` | Changes the font of the text. A full list of supported fonts can be found on the [Official Roblox Documentation site](https://create.roblox.com/docs/reference/engine/datatypes/Font).

"This is sample text!" with the applied font, italics, color and stroke.

**Color:** `**&lt;color ff0000&gt;**Lorem Ipsum**&lt;/color&gt;**` | Changes the text color to Red. Change "ff0000" to the HEX code of the color **without the pound (#)** you wish to use. (For example, 32cd32 for Lime Green.)

**Stroke:** `**&lt;stroke ff0000&gt;**Lorem Ipsum**&lt;/stroke&gt;**` | Adds a **red outline** to text. As with **Color**, change "ff0000" to the HEX color you want to use.

You can nest multiple tags within each other, as long as the closing tags are in the reverse order. For example, "`**&lt;font Oswald&gt;&lt;i&gt;&lt;color ff0000&gt;&lt;stroke 000000&gt;**This is sample text!**&lt;/stroke&gt;&lt;/color&gt;&lt;/i&gt;&lt;/font&gt;**`**"** would create "This is sample text!" in the Oswald font, italicized, colored red, with a black outline.

### Escape Forms[1]

If you want to render certain characters like &lt; or &gt; and exempt them from consideration as part of rich text tags, you can write them in their **escape form**. Just write the text that's under "Escape" and it should convert it to the Character version on signs in the game.

| Character | Escape | Example | Result |
|---|---|---|---|
| < | &lt; | x &lt; y | x < y |
| > | &gt; | x &gt; y | y > x |
| " | &quot; | &quot;x&quot; | "x" |
| ' | &apos; | &apos;xyz&apos; | 'xyz' |
| & | &amp; | yes &amp; no | yes & no |

### Trivia

- Rich text tags like Bold (`&lt;b&gt;&lt;/b&gt;`), Underline (`&lt;u&gt;&lt;/u&gt;`), and Strikethrough (`&lt;s&gt;&lt;/s&gt;`) have been tested and unfortunately **do not work.** Rich text tags that start with Font (such as `&lt;font transparency="#"&gt;&lt;/font&gt;`) will not work, as the game only reads the word **font** at the beginning and assumes it's for a font face.
- Rich text tags that start with Font (such as `&lt;font transparency="#"&gt;&lt;/font&gt;`) will not work, as the game only reads the word **font** at the beginning and assumes it's for a font face.
- If a rich text tag doesn't work in a sign, it will disappear from the text box entirely when confirmed.

### Gallery

1. ↑ 1.0 1.1 [https://create.roblox.com/docs/en-us/ui/rich-text](https://create.roblox.com/docs/en-us/ui/rich-text)

## Attribution

Taken from [&ldquo;Sign Text Formatting&rdquo;](https://oaklands.fandom.com/wiki/Sign_Text_Formatting) on the Oaklands Wiki, revision `20367`, last edited 2025-11-07T01:30:22Z by **BetaProto** and its contributors.

Licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). An archived snapshot, not a live mirror — corrections belong upstream.

[Read this page on the web](https://ding-ding-projects.github.io/oaklands-wiki/wiki/Sign_Text_Formatting/)
