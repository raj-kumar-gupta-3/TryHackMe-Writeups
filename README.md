TryHackMe - Letter (OSINT)

Platform: TryHackMe
Room: Letter
Category: OSINT
Difficulty: Easy
Status: Completed

Introduction

Today, I completed the Letter room on TryHackMe.

In this room, I had to investigate a damaged envelope, a handwritten note, and an old newspaper clipping to find the identity and age of a person.

At first, the information was not very clear, so I started looking at the small details and connecting the clues one by one.

Task 1 - OSINT
Step 1: Envelope Investigation

!Envelope

First, I carefully examined the envelope provided in the challenge.

I noticed a few interesting details:

French postal service (La Poste) branding.
A damaged and partially unreadable delivery address.
An orange postal barcode.
An SNSM reference.

These details gave me a starting point for investigating the delivery location.

Step 2: Newspaper Investigation

!Newspaper

Next, I examined the old newspaper clipping.

The newspaper was called L'Ouest-Éclair.

While looking through the headlines, I noticed references to:

Finistère
Amundsen
The North Pole

I used these clues to search for information about the historical event mentioned in the newspaper.

Step 3: Finding the Postal Code

After researching the address and location clues, I identified Penmarc'h in France as the delivery location.

The postal code for Penmarc'h is:

29760

Step 4: Historical Research

After identifying the location, I searched for historical events related to Finistère.

During my research, I found information about a maritime disaster that happened on 23 May 1925 in Penmarc'h.

This helped me understand the historical background of the newspaper clipping.

Reference:
https://kbcpenmarch.franceserv.com/la-catastrophe-du-23-mai-1925-selon-la-presse-locale.html

Step 5: Finding the Person

After reading the historical records, I found the name Yves-Marie Gourlaouen.

The record mentions that he was 15 years old and was a young sailor (mousse).

This information matched the details required by the challenge.

Reference:
https://kbcpenmarch.franceserv.com/la-catastrophe-du-23-mai-1925-selon-les-annales-du-sauvetage.html

Final Answers
Question 1: What is the postal code of the delivery address?

Answer:

text
29760

Question 2: What is the flag?

Answer:

text
THM{Yves-Marie_Gourlaouen_15}

What I Learned

While completing this room, I learned:

How to investigate damaged documents.
How to find useful information from old newspapers.
How to perform basic OSINT research.
How to search historical records and archives.
How to connect different clues to solve an investigation.
Conclusion

This was an interesting beginner-friendly OSINT challenge.

I enjoyed investigating the envelope and newspaper to find the historical information.

It also helped me understand that even small details can be useful when performing OSINT investigations.

Room Completed!

This writeup is part of my personal cybersecurity learning journey. Created for educational purposes.
