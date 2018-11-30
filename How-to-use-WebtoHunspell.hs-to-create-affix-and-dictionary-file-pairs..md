# Introduction

This Wiki article will walk through the process of using **WebtoHunspell.hs** to create affix and dictionary file pairs within a Unix terminal environment.


# Prerequisites

This article assumes the following prerequisites have been met:
 - A copy of the most recent version of **WebtoHunspell.hs** (can be found within this repository).
 - The Glorious Glasgow Haskell Compilation System (GHC), version **8.2.2** or newer.
 - All libraries that are imported in **WebtoHunspell.hs** have been installed locally.
   - You can use the following command to install the requisite libraries: **cabal install library-name**

# Getting Affix and Dictionary File Pairs from WebtoHunspell.hs

Generating affix and dictionary file pairs using WebtoHunspell.hs is a fairly simple three-step process.

## Step 1: Creating the JSON input file(s).

This step ensures that the paradigm information that will be used to generate affix and dictionary files is in the format that **WebtoHunspell.hs** requires.  The input you feed **WebtoHunspell.hs** should be separated on the level of **paradigm** (part of speech).  This means that you will need to have as many JSON inputs files as there are paradigms. 

Essentially, three fields are required:  
1. Name of the language paradigm (single string).
2. The slots that are present in said paradigm (any number of strings).
3. The words that you would like the affix and dictionary files to be modelled after. (any number of sub-documents).

Below is the required format for the JSON input files:

Example.JSON

```
{
   "paradigm_name" : "NameofParadigm",
   "slots" : [
   "any",
   "number",
   "of",
   "slots"],
   "words" : [
   {
     "any" : "someword",
     "number" : "anotherword",
     "of" : "someotherword",
     "slots" : "yetanotherword"
   },
   {
     "any" : "yesitsanotherword",
     "number" : "againanotherword",
     "of" : "letsmakeitanotherword",
     "slots" : "anotheranotherword"
   }
   ]
}
```

## Step 2: Place all JSON Input Files in an Empty Directory

**WebtoHunspell.hs** expects a directory where all of the input JSON files are located.  This means that you need to create an empty directory (_mkdir somedirectoryname_) and move the JSON input files you have created into this directory. 

## Step 3: Run WebtoHunspell.hs

Since **WebtoHunspell.hs** is written in Haskell, it can be run in several different ways.

The first way is to compile the Haskell script using GHC.  This will compile WebtoHunspell.hs into an executable:

```
$ ghc WebtoHunspell.hs
$ ./WebtoHunspell somedirectoryname/
```

The other way to run WebtoHunspell.hs is to use **runghc**, which is a functionality built into GHC that allows a Haskell script to be run without the need to compile it first:

```
$ runghc WebtoHunspell.hs somedirectoryname/
```

After running WebtoHunspell.hs, you will see two files in the current directory, **out.aff** and **out.dic**. 

You can then use these to test Hunspell with:

```
$ hunspell -d out
```


# Example JSON Input Files

The following are a couple of pretty simple example input files:

```
{
  "paradigm_name" : "Verb", 
  "slots" : [
  "root",
  "Present",
  "Past",
  "Participle"],
  "words" : [
  {
   "root" : "walk",
   "Present" : "walks",
   "Past" : "walked",
   "Participle" : "walking"
  },
  {
   "root" : "jump",
   "Present" : "jumps",
   "Past" : "jumped",
   "Participle" : "jumping"
  },
  {
   "root" : "buzz",
   "Present" : "unbuzz",
   "Past" : "buzzed",
   "Participle" : "buzzing"   
  },
  {
   "root" : "fly",
   "Present" : "flies",
   "Past" : "flown",
   "Participle" : "flew"
  }
  ]
}
``` 

```
{
  "paradigm_name" : "Noun", 
  "slots" : [
  "root",
  "Singular",
  "Plural"],
  "words" : [
  {
   "root" : "tree",
   "Singular" : "tree",
   "Plural" : "trees"
  },
  {
   "root" : "horse",
   "Singular" : "horse",
   "Plural" : "horses"
   }]
}
```
Author: [Matthew Mosior](https://github.com/Matthew-Mosior)