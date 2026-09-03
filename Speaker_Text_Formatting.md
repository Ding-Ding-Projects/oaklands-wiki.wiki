# Speaker Text Formatting

This page is for **Speaker** Text Formatting. For **Signs**, go to [Sign Text Formatting](Sign_Text_Formatting).

### About

Rich text tags are similar to XML/HTML tags where you must include both an opening and closing tag around the text. These allow you to change the font style, and have unique and interesting [Speaker](Speaker) text!

### Tags List[1]

**Bold**: **&lt;b&gt;**Lorem Ipsum**&lt;/b&gt;** | Makes text **bold**.

**Italics**: **&lt;i&gt;**Lorem Ipsum**&lt;/i&gt;** | Makes text _italic_.

**Underline**: **&lt;u&gt;**Lorem Ipsum**&lt;/u&gt;** | Adds an underline to text.

**Strikethrough**: **&lt;s&gt;**Lorem Ipsum**&lt;/s&gt;** | Strikes out text.

**Smallcaps**: **&lt;sc&gt;**Lorem Ipsum**&lt;/sc&gt;** | Turns text into Sᴍᴀʟʟᴄᴀᴘs.

A speaker using bold, italic, underlined, and smallcaps text at the same time

You can nest multiple tags within each other, as long as the closing tags are in the reverse order. For example, **&lt;b&gt;&lt;i&gt;&lt;u&gt;&lt;sc&gt;**This text is bold, italic, underlined, and in small caps!**&lt;/sc&gt;&lt;/u&gt;&lt;/i&gt;&lt;/b&gt;** would create "This text is bold, italic, underlined, and in small caps!" in bold, italic, underlined, and in smallcaps.

### Keywords

Speakers have two unique "tags", referred to ingame as Keywords. These work using signal values.

**Number**: **`{num}`** | Chats the power value it receives. For example, pressing a [Button](Button) will make it say "**10**", or connecting it to a [Number Interface](Number_Interface) with an input of 123 will make it say "**123**".

**Name**: **`{display_name}`** | Chats the display name of the UserID it receives. For example, connecting it to a number interface with an input of 155551426 will make it say "**Beta**", the display name of [Beta_Protogen](https://roblox.fandom.com/wiki/Player:Beta_Protogen) (UserID 155551426).

A mixture of tags and keywords used together in a speaker.

These can be inserted between text, and can even be formatted with the above Tags. For example, connecting a speaker to the top wire slot of a [Donator](Donator) and setting the speaker's text to "`**&lt;b&gt;**Thank you for your donation, **&lt;i&gt;**{display_name}**&lt;/i&gt;**!**&lt;/b&gt;** Fun fact: Your UserID is **&lt;u&gt;{num}&lt;/u&gt;**!" will output the first whole sentence in bold, display name in italics, and UserID underlined.`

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

- Rich text tags like Color (`&lt;color #&gt;&lt;/color&gt;`) and Font (`&lt;font Arial&gt;&lt;/font&gt;`) have been tested and unfortunately **do not work.** These tags will break speakers and show a mess of code instead of outputting the desired result.
- These tags will break speakers and show a mess of code instead of outputting the desired result.
- If a rich text tag doesn't work in a speaker, it will disappear from the text box entirely when confirmed.

### Gallery

1. ↑ 1.0 1.1 [https://create.roblox.com/docs/en-us/ui/rich-text](https://create.roblox.com/docs/en-us/ui/rich-text)

## Attribution

Taken from [&ldquo;Speaker Text Formatting&rdquo;](https://oaklands.fandom.com/wiki/Speaker_Text_Formatting) on the Oaklands Wiki, revision `20372`, last edited 2025-11-07T01:47:06Z by **BetaProto** and its contributors.

Licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). An archived snapshot, not a live mirror — corrections belong upstream.

[Read this page on the web](https://ding-ding-projects.github.io/oaklands-wiki/wiki/Speaker_Text_Formatting/)
