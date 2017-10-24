# Intro
This document will outline the details of the Slippi replay file (.slp). This file is in many ways the heart of Project Slippi and hopefully after reading this document you will be excited to contribute to the future of Melee.

Likely the first important thing to discuss about the file is "why?". Here are a few reasons:
1. **Bootstrapping Development** - Many people are interested in working on Melee related projects. Unfortunately right now the barrier to entry is quite high. A prospective Melee hacker would likely have to learn assembly and figure out how to get the information they need out of the game. Being able to describe the contents of a Melee game in an easy to understand file can help to kick-start future Melee software infrastructure.
2. **Common Language** - Having one file structure for games that are played on Dolphin or on console makes it possible for a healthy community to grow around it. It doesn't matter how the file is created or generated as long as the data exists in the same form any software designed to deal with that file will work.
3. **Archiving** - It's amazing how much data about Melee games we've lost over the years. Data that has not been collected is non-recoverable. There will never be complex game stats calculated from Mango vs Armada at Genesis 1. Taking the game and converting it to file means that that game can always be replayed, regenerated, or reprocessed. As more software is developed, we can rest easy knowing that any game that has been stored can take advantage of the new advancements.
4. **Sharing** - Capturing and uploading small replay files is much easier than doing the same with large files.

# UBJSON
The overall structure of the file conforms to the UBJSON spec (http://ubjson.org/).

UBJSON was chosen for a few reasons:
1. It should be very easy to understand as it greatly resembles JSON
2. It allows binary data to be stored without increasing file size much by taking advantage of the optimized container formats
3. Arbitrary metadata of various types can be easily added and quickly parsed

The .slp file has two core elements: raw and metadata.

# The raw element
The value for this element is an array of bytes that describe discrete events that were sent by the game to be written. These specific events will be broken down later. The data for the raw element is the largest part of the file and is truly what defines what happened during the game.

The element is defined in optimized format, this is done such that the metadata element can be found and parsed much more easily irrespective of what size it is. The optimized format also enables the type definition to be dropped for each array value which greatly conserves space.

The lead up to the data will look like the following: `[U][3][r][a][w][[][$][U][#][l][X][X][X][X]`

Each value in brackets is one byte. The first 5 bytes describe the length and name of the key - in this case "raw". The remaining bytes describe the value. In this case the value is an array of type uint8 of length XXXX. The l specifies that the length of the array is described by a long (32-bit number).

It is important to note that while the game is in progress and the data is being actively written, the length will be set to 0. This was done to make overwriting the size easier once all the data has been received.