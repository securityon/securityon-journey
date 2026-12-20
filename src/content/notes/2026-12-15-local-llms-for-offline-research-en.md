---
title: "Preparing Local LLMs for Offline Research"
description: "Two models gave me 18 and 20 for the same code. I tested code review, Korean passage retrieval and email masking."
lang: en
translationKey: local-llms-for-offline-research
pubDatetime: 2026-12-15T00:00:00+09:00
sortOrder: 1
tags:
  - research-journey
  - windows
  - workstation
  - wsl2
  - offline
  - local-llm
  - reproducibility
featured: false
draft: false
---

```python
print(sum(x*x for x in range(6) if x % 2 == 0))
```

I asked for the output of this line of Python, followed by a one-sentence explanation. Qwen3.5 9B had a short answer.

```text
18
```

I sent the same question to Qwen2.5-Coder 7B. Its reply, translated from Korean, was as follows.

> The standard output is 20. This code prints the sum of the squares of the even numbers from 0 to 5.

When I ran the code in Python, I got `20`. The even numbers in `range(6)` are `0`, `2` and `4`, so their squares add up to `0 + 4 + 16`. I could check that sum myself. But if I asked a model to change a piece of code on a restricted network, how would I check the result on the spot?

This is the tenth Note in my Windows research workstation series. On 15 December, after the updates and WSL restore test I described in [the previous Note](/notes/en/research-environment-update-before-network-restrictions/), I picked a few everyday tasks to try. I ran all five new models from files on the laptop and kept the internet connected throughout these tests.

## 1. Five models for different tasks

In September I ran `qwen3.5:4b` in **Ollama** with the laptop disconnected from the internet, as I described in [“Validating the Research Environment Under Physical Network Isolation”](/notes/en/end-to-end-offline-research-environment-validation/). In December I checked that the same model still responded after updating Ollama to `0.40.22`. I kept it and added five models.

| Intended use                        | Model                              | Example I tried                                      |
| ----------------------------------- | ---------------------------------- | ---------------------------------------------------- |
| Everyday questions and explanations | `qwen3.5:9b`                       | Preparing to read papers offline                     |
| Python code review                  | `qwen2.5-coder:7b-instruct-q4_K_M` | Predicting output and revising a condition           |
| Classifying short research notes    | `granite4.2:3b`                    | Identifying the type of contact detail in a sentence |
| Retrieving Korean passages          | `qwen3-embedding:0.6b`             | Finding the passage relevant to a query              |
| Masking personal information        | `openai/privacy-filter`            | Email addresses in Korean and English sentences      |

The first three are available for chat in the Ollama app on Windows. I used the local API to keep a record of the prompts and replies, without installing a separate web interface. The embedding model I used for retrieval took sentences and returned arrays of numbers. I loaded **OpenAI Privacy Filter** in my existing PyTorch environment under WSL2 to mask email addresses.

## 2. Checking the output and the missing zero

I went back to Qwen3.5 9B and asked it to list the elements of `range(6)`, the ones that passed the condition, their squares and finally the output. This time it picked `0`, `2` and `4`, calculated `0 + 4 + 16` and gave me `20`. Changing the wording changed the answer, so I could not tell why the model had given me `18` the first time.

For the second example I chose a problem that can arise when cleaning data. Pass an observation with a value of `0` to this function and it disappears.

```python
def clean(xs):
    return [x for x in xs if x]
```

I asked Qwen2.5-Coder to exclude only `None`.

```python
def clean(xs):
    return [x for x in xs if x is not None]
```

Take `[0, None, False, 3]` as an example. The original `if x` would leave just `[3]` because `0` and `False` also count as false. With `if x is not None`, only `None` should disappear, leaving `[0, False, 3]`.

I did not run the generated code itself. I wrote a separate expression and checked its result against `[0, False, 3]` for the same input. That distinction matters when a missing observation and a measurement of zero have different meanings.

I chose the `Q4_K_M` quantisation of [Qwen2.5-Coder 7B](https://ollama.com/library/qwen2.5-coder:7b-instruct-q4_K_M). With the context set to `4,096` tokens, Ollama reported about 4.76 GB for both the loaded size and the amount in GPU memory. Two examples give me little basis for ranking coding models. What helped me check this change was a short list containing `0`, `None` and `False` together.

## 3. Finding the closest passage first

In [“Local LLMs and Research Notes on MacBook”](/notes/en/macbook-local-llm/) in October, I described how I retrieved passages from published Notes and sent them to the model with the question. I compared pairs of consecutive characters shared by the question and each passage. When I asked about a precision setting, the right passage ranked first, yet the model cited a different one.

This time I wanted to see whether an embedding model could find a relevant passage when the wording differed. I had the program display just the passage numbers and scores so I could inspect the ranking myself.

The query was “도서관에서 빌린 책을 잃어버렸어요.” (“I lost a book I borrowed from the library.”) I used the two Korean passages below.

| Passage number | Passage as entered                                       | Cosine similarity |
| -------------- | -------------------------------------------------------- | ----------------- |
| 1              | 서울의 일기예보입니다.                                   | 0.0936            |
| 2              | 대출한 책을 분실하면 도서관 안내 데스크에 신고해 주세요. | 0.5691            |

The embedding model represented the query and each passage as a vector of 1,024 numbers. Cosine similarity measures how closely two such vectors point in the same direction. The second passage tells borrowers to report a lost book at the library desk. It ranked ahead of the Seoul weather forecast despite using different Korean expressions for borrowing and losing a book. The score of `0.5691` is not the probability that the passage answers the question correctly.

What I would like to find this way are the notes I make on methods and sample selection as I read papers. The current tool takes up to 12 short passages entered by hand. Extracting text from PDFs and indexing a whole folder of papers are still on my list.

## 4. Identifying a contact detail and locating its boundaries

I gave Granite a Korean sentence containing a fictitious email address and asked whether it contained an email address, a telephone number or neither. I asked it to omit the address itself.

```text
{"type": "email"}
```

I could use that result to classify a note. To mask the address and keep the rest of the sentence, I also needed to know where the address began and ended.

I saved the model files and tokeniser for [OpenAI Privacy Filter](https://huggingface.co/openai/privacy-filter) on the Windows drive. In WSL, I restricted loading to local files and wrote a small Python tool to replace the spans the model identified in the original text. A CPU test with two fictitious addresses produced the following output.

```text
제 이메일 주소는[private_email]입니다.
My email address is[private_email].
```

The tool masked both addresses and took out the space before each one. In the Korean sentence it preserved “입니다”, the ending attached directly to the address.

To mask text before entering it into Ollama, I have to run this tool separately. With only two examples to go on, I would still check the remaining text for details it missed.

## 5. Files I still need after restoring WSL

The model directory held 33 files at the start. After adding the models for chat, classification, retrieval and masking, I counted 65. The coding model brought the total to 74. These counts include configuration files, indexes and metadata as well as weights.

I compared the SHA-256 hashes of the original 33 files with my earlier record and saved a separate inventory at 65 files. When I checked the final nine additions, I read the preceding 65 files again. All their hashes matched. The five additions increased the combined file size by about 16.94 GB.

The WSL backup I had restored earlier did not contain the model files on the Windows drive. That drive had remained accessible throughout the restore test on the same laptop. To start again on another storage device, I would need the model files, the verification records and the code for retrieval and masking alongside the WSL backup.

The next time I disconnect the laptop, I plan to reuse these examples. I can check whether I get `20` for the first piece of code and whether the second keeps both `0` and `False`. I can also see whether the library notice ranks ahead of the weather forecast and whether “입니다” survives when the tool masks the email address immediately before it.
