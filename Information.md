# Remove words and paradigms

## Removing words

`curl 'https://ws.spraakbanken.gu.se/ws/morfologilabbet/removetable?identifier=trams..nn.1&lexicon=votiska' -u 'username@example.com'`

## Removing paradigms

`curl 'https://ws.spraakbanken.gu.se/ws/morfologilabbet/removeparadigm?identifier=p_trams&lexicon=votiska' -u 'username@example.com'`

This will be rejected if the paradigm still has any words connected to it. To remove it anyway, add the flag: `force: true`. Only do this if absolutely necessary! Try to remove the words first instead.