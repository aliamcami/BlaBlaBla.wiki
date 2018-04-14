# SentenceGeneratorPotocol
**static func random() -> String**<br>
It must return any random sentence. 

**static var all : [() -> String]**<br>
It must return a set of possible random sentences. To this point in time, the SentencesGenerator implemented are English and Portuguese, we have a variety of functions mixing the wordlist in different orders to obtain different sentences, in different sizes and meanings.

**typealias wl = WordListProtocol**<br>
Defines the wordList to be used on the SentencesGenerator 

Ps.: Since the framework is build as static, there is an extension for SentenceGeneratorProtocol making the init private. 

# WordListProtocol
Defines the main wordlists needed to build the sentences.
- static var countries: [String] {get}<br>
<br>List of continents, countries, states, cities... 
- static var places: [String] {get}
<br>List of places contained in any city.
- static var adjectives: [String] {get}
<br>List of Adjectives to apply to animals
- static var animals: [String] {get}
<br>List of animals, magic/mystic creatures, or anything one can be
- static var objects: [String] {get}
<br>List of inanimate objects
