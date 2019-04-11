## Introduction

In 1950, computer scientist Alan Turing published _Computing Machinery and Intelligence_, a groundbreaking paper that brought the discussion of artificial intelligence to the forefront of the field of computing. Since then, creating an artificial agent that can simulate human-like intelligence has been an ultimate goal for many computer scientists. However, cracking AI and NLP has been a notoriously difficult problem, mainly due to the complexity, disorder, and nuance embedded in natural language. As such, we are still very far away from a realistic AI / chatbot. However, significant strides and innovations in the field since then have led to dramatic improvements.

<div align="center">
<a title="See page for author [Public domain], via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:Alan_Turing_Aged_16.jpg"><img width="256" alt="Alan Turing Aged 16" src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a1/Alan_Turing_Aged_16.jpg/256px-Alan_Turing_Aged_16.jpg">
</a>
<p>Figure 1: Alan Turing, 20th Century Computer Scientist</p>
</div>

> Image courtesy of https://commons.wikimedia.org/wiki/File:Alan_Turing_Aged_16.jpg

## The Turing Test as a Measure of Intelligence

In his paper, Turing envisioned a namesake "Turing Test", in which a computer would compete against a human. A human judge would hold two separate conversations, one with an AI or chatbot, and one with another human. The chatbot would pass the test if its conversation could not be distinguished from that of the human's by the (human) judge. A chatbot needs to have some sort of world knowledge, short-term memory, encoding of meaning, among a plethora of other things in order to be successful; if it can successfully emulate human conversation, so much so to fool a human, it is deemed intelligent.

<div align="center">
<a title="Juan Alberto Sánchez Margallo [CC BY 2.5 (https://creativecommons.org/licenses/by/2.5)], via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:Turing_test_diagram.png"><img width="512" alt="Turing test diagram" src="https://upload.wikimedia.org/wikipedia/commons/5/55/Turing_test_diagram.png"></a>
</div>
<p>Figure 2: The Turing Test in practice: Human evaluator (C) holds two conversations, one with the chatbot (A), and one with another human (B). The evaluator determines, to the best of his ability, whether (A) of (B) is human.</p>

> Image courtesy of https://commons.wikimedia.org/wiki/File:Turing_test_diagram.png

Early attempts at developing chatbot that could pass a Turing Test mostly relied on hardcoding responses and the statistical [bag-of-words model](https://machinelearningmastery.com/gentle-introduction-bag-words-model/). While this approach works in some cases, it is generally very limited and does not scale well. Hardcoding responses and the bag-of-words model generally leads to repetitive and robotic responses, mainly because the agent cannot respond to novel inquiries. Examples of such early chatbots are [ELIZA](http://psych.fullerton.edu/mbirnbaum/psych101/Eliza.htm) and [PARRY](https://www.botlibre.com/browse?id=857177). PARRY is an interesting case study, as the chatbot conveyed itself as a paranoid schizophrenic. This "cover" was meant to conceal its shortcomings discussed previously. When tested against schizophrenic patients, PARRY passed the Turing Test. While notable, it does beg the question as to what metrics should be used when evaluating intelligence of artificial agents. A live demo of PARRY can be found above; even after a simple conversation with PARRY, it is clear the chatbot does not have conventional markers of intelligence, despite passing specific instance of the Turing Test.

## The Loebner Prize

In 1990 the Loebner Prize was launched, an annual AI competition in search of the best chatbot. Since its inception, no entries have passed the Turing Test. However, the best performing chatbots are awarded monetary prizes each year. The most recent winner was [Mitsuku](https://www.pandorabots.com/mitsuku/), a chatbot developed by _Steve Worswick_. He has a great [Medium post](https://medium.com/pandorabots-blog/mitsuku-wins-loebner-prize-2018-3e8d98c5f2a7), where he describes the process of developing Mitsuku, entering and winning the contest.

There have been several criticisms about the competition, mainly the metrics it uses to judge the chatbots.
1. It encourages the use of tricks, like those found in ELIZA and PARRY.
2. The Turing Test is not a perfect measure of intelligence.

The primary concern deals with the metrics which the judges use to determine the intelligence of the chatbots. Chatbots that use deception and imitation to appear human-like are rewarded using the current system. Furthermore, a robust chatbot may have certain characteristics such as never making any typos or never using any slang in its responses. If a chatbot has these characteristics, should it be deemed non-intelligent? An alternative method would be to use a variation of the Turing Test, in which conversations were judged based on their level of engagement and understanding. Humans are fallible, and because so, designing a metric based solely on them will lead to skewed results. This system provides a more objective metric for judging intelligence and is briefly discussed by Worswick, when listing his future concerns in his post.

## The Current State of Chatbots

Chatbots today employ a mix of deep learning and other statistical models to produce coherent and relevant responses like never before in history. While not perfect, deep learning models are capable of forming rational responses to novel inquiries, a characteristic not present in early chatbots, by training over large datasets of conversations.