## Neural Machine Translation

Neural Machine Translation, as implemented in Tensorflow, uses an Encoder-Decoder model in conjunction with a Recurrent Neural Network.

![](https://github.com/tensorflow/nmt/blob/master/nmt/g3doc/img/encdec.jpg)

Figure 1: The Encoder-Decoder Model: An input sentence is tokenized into individual words, and then converted into a high-dimensional vector that attempts to encode meaning. The decoder converts this vector back into a translation; this one of the core technologies behind Google Translate.

> Image courtesy of https://github.com/tensorflow/nmt/blob/master/nmt/g3doc/img/encdec.jpg

***

## Encoder-Decoder Architecture

An important note about this method is that each sentence is analyzed as a whole; a complete thought will be encoded at each time step. The figure below, shows a more in depth model of Encoder-Decoder architecture. Both the encoder and decoder are implemented using recurrent neural networks, or RNNs. RNNs are particularly useful for working with text because they include a temporal axis. Because text is sequential, RNNs can leverage its temporal dimension during training.

The complete model works in the following steps:

1. Embeddings: Each word in the input is vectorized.
2. Encoding: At each time step (iterating from left to right in the figure), information from the current embedding is obtained and propagated to the next node. In this way, by the end of the sentence, a representation of the entire thought is produced.
3. Decoding: A second neural network decodes the encoding by doing the reverse of Step 2, and predicts the most suitable words for the output.

![](https://cdn-images-1.medium.com/max/1600/1*Ismhi-muID5ooWf3ZIQFFg.png)

<p align="center">Figure 2: Encoder-Decoder RNN Model</p>

> Image courtesy of https://cdn-images-1.medium.com/max/1600/1*Ismhi-muID5ooWf3ZIQFFg.png

***

## What does translation have to do with chatbots?

Figure 1 displays an English-to-French translation, while Figure 2 displays a more familiar question and response format one might expect from a chatbot. It turns out, both of these models are functionally the same. The latter can be thought of as an English-to-English translation, where the question is the input and the response is the output. In fact, all the Neural Machine Translation Model (NMT) is doing is mapping a set of inputs to a set of outputs. Thus, this model is called a Sequence to Sequence type model, of Seq2Seq, which can be used in many other applications outside of machine translation.

## Long Short-Term Memory (LSTM)

Long Short-Term Memory is an additional architectural pattern commonly found in RNNs, specifically those that deal with translation. At a high level, what this adds are feedback connections. Some nodes have connections to previous nodes and propagate information backwards. The back propagation of information in the network simulates memory, which makes it good at making predictions and keeping track of long "trains of thought."