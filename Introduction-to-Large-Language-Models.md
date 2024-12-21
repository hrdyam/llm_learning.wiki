In NLP area, we need to represent words/ sentences as vectors to work with them. 

   - Bag of words
     Create vectors out of the vocabulary in the corpus. This way can represent sentences in vectors. We do not get representation for a work, but for a document. 
     Disadvantages:
     - Sparse vectors
     - Cannot capture meaning of words.

   - Dense vectors for better representation.
     Here comes the concept of embedding - an attempt to capture the meaning.`Word2Vec` leverages neural network to generate these semantic representations. Creating training data for word2vec is done like this - a `word` is considered as centre word, neighbouring words (with a window size parameter) are considered as co-occurring words and hence target label is 1. Randomly picked 2 words are considered to be words that seldom occur together, hence target labelled as 0.

   - Word2Vec train a neural network using this training data where the task is to predict if the input 2 words are neighbours or not. At the end of training, we have embeddings for every word in the training data which in it's vector space - neighbouring words are nearer than dissimilar words.
