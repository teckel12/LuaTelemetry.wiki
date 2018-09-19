### Currently supported
* [ ] Czech (cz)
* [ ] Dutch (nl)
* [x] English (en)
* [ ] French (fr)
* [x] German (de)
* [ ] Hungarian (hu)
* [ ] Italian (it)
* [ ] Polish (pl)
* [ ] Portuguese (pt)
* [ ] Russian (ru)
* [ ] Slovak (sk)
* [ ] Spanish (es)
* [ ] Swedish (se)

### Adding new language
To add support for one of the above languages, two things are required:

1. Language audio files need to be created.  Here's is a [list of all the audio files required](https://github.com/iNavFlight/LuaTelemetry/tree/development/dist/iNav/en)

1. A `lang_XX.lua` language translation file needs to be created.  Here's an example of the German translation file:
[lang_de.lua](https://github.com/iNavFlight/LuaTelemetry/blob/development/src/iNav/lang_de.lua)
(note the maximum character length notes)

The audio and translation files can be submitted in a PR or you can [create a feature request issue](https://github.com/iNavFlight/LuaTelemetry/issues/new/choose) and attach the files and I'll take care of it.  Either way, be prepared to possibly do some tweaking if the translation lengths are too long.