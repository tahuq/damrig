# damrig

Clock page CLK2612222155C, published 2026-12-22 21:55 UTC.

damrig generates tidy slide outlines from a folder of raw field notes, for teachers who run outdoor science units and want a short deck each Friday without spending their weekend building one. It reads the notes, groups observations by theme, and writes an outline with one headline per slide and a suggested photo caption for each.

## The workflow

Students and teachers often gather notes in a loose format: a list of sightings, a sketch with a label, a measurement written on the back of a leaf. damrig asks only that each note be saved as a plain text file in the week's folder, with the date at the top. The tool does not care about spelling, punctuation, or neatness. It only needs enough words to find the themes.

Run damrig outline with the folder name and a target slide count. The default is eight slides, which fits a fifteen minute review. The tool sorts observations into clusters, picks the most frequent terms in each cluster as the headline, and lists the notes that support it. Each cluster becomes one slide, and any leftover notes go into an appendix slide titled Also noticed.

## Themes

The clustering step uses a simple count of shared words after removing a short list of common words that appear in almost every note. A handful of field terms such as stream, moss, or beetle are treated as strong signals, so the clusters tend to reflect the biology of the week rather than the grammar of the students. Teachers can add their own strong terms in the settings file.

Clusters are not always right. If a class spent a day measuring soil, the soil notes may be split across two slides when they belong together. damrig prints the cluster sizes so the teacher can merge or split them before the deck is built.

## Captions

For every note that mentions a photograph, damrig writes a suggested caption. Captions follow a fixed pattern: what was seen, where, and when. Teachers are encouraged to rewrite them in the students' own words, and the tool keeps the original text in a comment so the source is never lost.

## Output

The outline is written as a markdown file, with headings for slides and bullet points for the supporting notes. Most presentation programs can import this format directly, and a teacher can also paste it into a document. A companion command writes the same outline as a plain list for printing on a single page.

## Privacy

Field notes sometimes include names, locations near a child's home, or other details that should not leave the classroom. damrig runs on the teacher's own computer and sends nothing over the network. The settings file includes a redaction list, and any term on that list is replaced with a neutral word before the outline is written.

## Limits

damrig does not judge whether a conclusion is scientifically sound. It cannot tell a careful measurement from a guess, and it does not check units. It is a drafting aid that saves time on the arrangement of material, and the teacher remains responsible for the content of every slide.

It also struggles with notes written in a second language or with very short fragments. When a note contains fewer than four words, the tool places it in the appendix instead of forcing it into a cluster.

## Settings

The settings file controls the target slide count, the list of strong terms, the redaction list, and the name of the output folder. Changes take effect the next time the outline command runs. The file uses simple key and value lines, and comments begin with a hash mark.

## Repeat use

Because the tool writes outlines rather than finished decks, a teacher can rerun it after adding late notes without losing earlier edits. Keep the edited outline in the same folder under a different name, and damrig will leave it alone.

## Support

Report problems with a copy of the note folder that has been stripped of personal details. Include the command you ran and the settings file. Most issues come from a strong term that is too broad or a redaction entry that is too narrow, and both are easy to fix once seen.
