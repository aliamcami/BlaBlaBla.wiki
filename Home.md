**Welcome to the BlaBlaBla wiki!**
The entire framework is build as static, meaning there is nothing unique to one instance of the main classes. 

#Protocols
We have 2 main protocols: 
- [SentenceGeneratorProtocol (SPG)](Protocols)
- [WordListProtocol (WLP)](Protocols#wordlistprotocol)

Every class that implements SPG must have its own WordList (another object that implements the WLP). 