# Splitting rules

Rules for splitting a script in any language into telop cards. Read the script in its own language and cut where a native reader would pause. The format template from `learn-video-format` comes first: if it gives a different line length, number of lines, or timing for a role, follow the template.

## 1. Where to break

Try these places in order, and stop at the first one that gives cards that fit:

1. The end of a sentence. Never put two sentences on one card.
2. Other punctuation: a comma, colon, dash, or the language's own marks.
3. A place where a speaker would take a breath, such as between two clauses, or before a conjunction.
4. Between two units of meaning (a phrase that is understood as one piece).

One card is one unit of meaning: one sentence, or one clause of a long sentence. The same places apply to line breaks inside a card.

## 2. What to keep together

1. Never break inside a word, a name, a number and its unit, or a fixed phrase.
2. Never separate a small grammar word from the word it belongs to.
3. Never leave a card with only one or two words. Join it to the card before or after it. If that makes the card too long, split the whole sentence again by meaning.
4. Use as few cards as the limits allow. Within one sentence, keep two pieces together when they fit on one card. A short opening phrase such as "Today," or "For the leaves," joins the clause after it.
5. When a card has two lines, keep them close in length when you can.

## 3. Languages without spaces between words

Examples: Japanese, Chinese, Thai. There is no space to show where a word ends, so find the words and phrases by meaning first, then break only between phrases. Never cut at a fixed number of characters.

1. Never start a line with a closing mark: a comma, a full stop, a closing bracket or quotation mark, a question or exclamation mark, or a mark that belongs to the character before it. Never end a line with an opening bracket or quotation mark.
2. Japanese: break only between bunsetsu (a content word plus the particles and endings attached to it), for example after a particle such as wa, ga, o, ni, de, to, or mo, or after a comma. Never start a line with a particle, a small kana, or the long-vowel mark. Keep a modifier with a short noun it describes ("the things that appear" is one piece), and keep set endings such as "kamo shiremasen" and "to iu koto" whole.
3. Chinese: keep a measure word with its number and noun, and keep particles such as de, le, and ma with the word before them.
4. Thai: spaces mark phrases or sentences, not words, so a space is a good place to break. Between spaces, break only between whole words, and never separate a vowel or tone mark from its consonant.

## 4. Languages with spaces between words

Examples: English, Spanish, German, Korean. Break only at a space.

1. Good places are after punctuation and before a conjunction or preposition (in English: and, but, so, to, with, for, in, on, like). If neither gives a card that fits, break between a verb and its object, as in "Thank you for spending / this quiet time with me,".
2. Never separate an article or adjective from its noun, a first name from a last name, a pronoun from its verb, or tight pairs such as "have to", "going to", and "want to". Apply the same idea to the matching words in other languages.

## 5. Length and lines

Count by width. A full-width character (Japanese, Chinese, Korean, full-width punctuation, emoji) is 1. Any other letter, digit, space, or mark is 0.5. A mark drawn above or below another character, such as a Thai tone mark, is 0.

1. Mostly full-width scripts: up to 20 per line for talk, captions of speech, the opening, and the ending; up to 13 per line for reading text in a narrow box. Use one line when the phrase fits, and a second line only when it does not. Use a third line only for reading text in a box.
2. Other scripts: up to 42 characters (a width of 21) on one line. Use a second line only when one line cannot hold the phrase. In a narrow box, use up to 26 characters per line and up to three lines.
3. Never use more than three lines.
4. Every line must also fit the image: at the template's font size it must stay inside about 92% of the image width, or the width of its box.

## 6. Punctuation and wording

1. Reading text (a quote, a lesson, a passage from a book or worksheet): keep the punctuation exactly as written. Fix clear typos and mention each fix when you show the list.
2. Talk and captions of speech: keep the script's punctuation, including at the end of a card. The exception is Japanese and Chinese: keep commas inside a line, but at the end of a line or card do what the past videos do; if the template does not say, drop the comma or full stop there, as most captions in these languages do. Always keep question and exclamation marks, and add a question mark to a real question that has none.
3. Captions made from a speech transcript: remove fillers (in English: um, uh, you know; in Japanese: ee, ano, maa, etto) and fix words the speech recognition got wrong. List the fixes you are not sure of for the user.
4. A title card is written in the brackets the past videos use. If there are none, use square brackets, or lenticular brackets (U+3010 and U+3011) for Japanese.

## 7. Display time

1. A video with a voice: each card follows the voice. Start it when its first word is spoken, and end it when the next card starts or the voice stops. Show it for at least 0.7 s. Never let a card cross a scene cut.
2. A voice is planned but its timing is not known yet: use about 0.5 s + characters ÷ 20, at least 1.2 s, for languages with spaces. For mostly full-width scripts, use rule 3. Tell the user these times are estimates.
3. A video with music only, where the viewer reads at their own pace: 2 s + width ÷ 3.5, at least 5 s. For a short, quick opening: 2 s + width ÷ 4.5, at least 4 s. Width is counted as in section 5.
4. When the cards must fill a fixed part of the video, stretch or shrink all the times in that part by the same ratio.
5. In a video with music only, leave about 0.3 s between cards, and the gap from the template between sections.
