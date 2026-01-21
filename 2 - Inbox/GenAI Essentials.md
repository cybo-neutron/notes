---
noteID: d754a936-2a83-4627-932d-c437abdb7c1e
---
### Text processing
- Key techniques used to turn messy text into usable input
	- tokenization : splitting raw text into smaller units called tokens
		- By breaking text into tokens machines are able to interpret what the user wants to say.
		- Models can effectively process and generate response that are more human-like
		- Types
			- Word tokenization : splits text to individual words
				- eg : "GenAI is cool" -> `['GenAI', 'is', 'cool']`
			- Subword tokenization : breaks words to smaller units
				- eg : "unhappiness" -> `['un','happiness']`
			- Character tokenization : splits text into individual characters
				- 
		- Real world applications often use some popular library for tokenization
			- NLTK, spaCy, Hugging Face's tokenizers
	- Normalization
		- Words have different variations. 
			- for eg. run, running, ran
		- This causes inefficiency by forcing models to learn redundant patterns
		- Word normalization solves this issue.
		- 2 types of normalization
			- stemming
				- rule based process that truncates words by removing common prefixes or suffixes.
				- Quick and simple, ideal for document classification and search engine indexing.
				- Popular algorithms
					- Porter stemmer
					- Snowball stemmer
				- eg. `run,runs,running` -> `run`
				- Not very efficient
					- eg : `ran` x `run`
					- eg: `happily` -> `happi`
			- lemmatization
				- stemming is not very efficient
				- Lemmatization is a more sophisticated approach to mapping words to their base or dictionary form ( a lemma)

		- stemming vs lemmatization
			- use stemming when speed is your priority and not accuracy.
			- use lemmatization when accuracy is the priority

- Context embeddings
	- interpret word's meaning based on surrounding text.
- Some other text processing techniques
	- lowercasing
	- Remove stop words: drop common words like `the`, `is`, `a` etc.
	- strip punctuation
	- handle escape characters and numbers
	- expand contractions
		- `don't` -> `do`,`not`
	- Fix common misspellings
	- Standardize abbreviations and acronyms
		- AI -> Artificial Intelligence


### Natural Language Processing
- enables machines understand human language
- Methods
	- simple rule-based algorithms
	- Bag of Words
		- Instead of rules, it counts how often each word appears, ignoring grammar and order.
			- `cat sat on mat` is treated equally as `on mat cat sat` OR `on mat sat cat`
		- fast and straightforward.
		- popular in early search engines and text classification
		- Limitations :
			- lacks sentiment analysis or translation where word order matters.
			- treats every word the same. 
				- common words like `the`,`is` etc overshadow more meaningful ones
	- TF-IDF
		- Term Frequency-Inverse Document Frequency
		- addresses above issues
		- assigns higher weights to  words that are frequent in a particular document but rare across other documents
		- Term Frequency (TF)
			- `TF(w) = count of word w in a document / total count of words in the document`
		- Inverse Document Frequency (IDF)
			- how rare a word is across documents
			- `IDF(w) = log ( total number of documents / number of documents containing word w )`
		- Calculation
			- `TF-IDF(w) = TF(w) * IDF(w)`
		
		- Limitations : 
			-  Ignores word ordering
			- Treats words as isolated tokens
			- 
			
	- n-gram models




### Vectorizing languages
- Traditional NLP methods treat text as isolated tokens of words with no sense of meaning or connection
- word embeddings
	- words as vectors in a continuous space where similar words appear close together.
	- these vectors are dense
		- they use far less dimensions than Bag of Words or TF-IDF
		- yet carry much richer information
		- each dimension reflects some liguistic features, such as topic, sentiment, or gramatical role.
		- 
		- bridge between simple frequency based methods and modern deep learning.
		- powerful breakthrough
			- Word2Vec
				- it showed that embeddings could capture not only similarity but also relationships between words
				- approaches used by Word2Vec to learn embeddings
					- Continuous Bag of Words (CBOW)
						- Predicts the missing word in a sequence based on its surrounding context.
						- 
					- Skip-Gram
						- Unlike CBOW, which predicts the center word from its surrounding context, **skip-gram** does the reverse—it predicts the surrounding context words based on the center word.
				- limitations
					- large vocabularies are inefficient
					- Embeddings are static
			- GloVe
				- Global Vectors
				- While Word2Vec learns from local context, **GloVe (Global Vectors)** looks at the bigger picture. It builds embeddings from a global co-occurrence matrix that tracks how often words appear together across an entire corpus
				- Strentghs
					- Global perspective
				- Limitations
					- static vectors 
				
			




