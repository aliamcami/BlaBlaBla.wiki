**Welcome to the BlaBlaBla wiki!**
The entire framework is build as static, meaning there is nothing unique to one instance of the main classes. 

# Protocols
We have 2 main protocols: 
- [SentenceGeneratorProtocol (SPG)](Protocols)
- [WordListProtocol (WLP)](Protocols#wordlistprotocol)

Every class that implements SPG must have its own WordList (another object that implements the WLP). 

# Classes
## Sentence Generators 
These are the classes that produce and returns random sentences. All must implemente SPG. 
- [PtBrSentenceGenerator](PtBrSentenceGenerator)
- [EnSentenceGenrator](EnSentenceGenrator)

## Word Lists
One wordList for each language implemented. 
- PtBrWordList
- EnWordList

## Extensions
There are some extensions used on this Framework:
- ARRAY: .random()
- INT: .random()
- STRING: .concat(String...), .capitalizingFirstLetter()