# General
#TODO: introduction

## The Basics
#TODO: transfer info from Clangen Vibes section of bible

## Warriors Terminology
#TODO: transfer info from bible (include season spelling/capitalization here)

## Other Animal Guidelines
#TODO: transfer info from bible

## General Grammar/Writing Standards
#TODO: transfer info from bible

## Being Mindful of Disabilities
_by grif and scribble (scribblecrumb)_

When writing events related to permanent conditions, we need to be very mindful to avoid ableist rhetoric and inspiration sensationalism.  Some key points to avoid are as follows:

- The idea that a cat is closer to a kitten than an adult
>EG: "crawling" for paralysed cats - this implies they are weaker and also implies they are kit-like. This then takes away the paralysed cat's perceived ability to decide for themself, even though it's accidental. 
>INSTEAD: use "clambering", "climbing", "stalking" - these allow a paralysed cat to give themselves agency. 
>EXCEPTIONS: "Dragged" can be used in an emotional usage, such as "Poppyheart... drags herself to her front paws, complaining about dawn patrol". 

- The idea that a cat "isn't" effected by their disability
>EG: "Wolfclaw... is proud that they can still work like the rest of the clan." This makes it seem like the cat is comparing themselves to the abled cats, and sets up standards where a disabled cat cannot show their disability. This eventually means you're implying it's somehow "lesser" to be disabled. It might make sense for an insecure cat, but be careful!
>INSTEAD: Allow the disability to effect them, and focus on their personal achievements rather than comparing them to other cats. 
>EXCEPTIONS: "Raspy lungs", "joint pain", "allergies", "persistent headaches", "constantly dizzy", "recurring shock" - you can reword these into being happy their disability isn't as harsh this moon. These disabilities all come in "waves", where you can have a few days where you aren't as affected, and a few days where you're effected lots. 

- The idea that a disability is only negative
>EG: Any thoughts that give the idea that they'd prefer to be dead, excessive sadness about being disabled, etc.
>INSTEAD: Balance the thoughts out! Give them good thoughts alongside the bad! 

- The idea that disabled cats can't make their own choices
>EG: Excessive thoughts that imply a cat asking for another's opinion. 
>INSTEAD: Balance out the thoughts. Treat it like any other cat!
>EXCEPTIONS: Personality basis - insecure/gloomy/charismatic cats are more likely to ask for other opinions on personal things. 

- The idea that disability is inherently worse than being abled
>EG: Thoughts that imply shame or inherent upset about being disabled, comparison to abled cats, etc.
>INSTEAD: Use benign embarrassment! Maybe a cat with lasting grief fell asleep during a ceremony, or a cat with partial hearing loss misheard a request and brought moss instead of a mole.

When in doubt, please ask for feedback! We have multiple disabled contributors on the team and they've lended us their valuable perspectives time and time again.

## Coding Terms for Writers to Know
#TODO: transfer info from bible

# Pronoun Tags
#TODO: transfer info from pronoun tag doc

# Tag Lists
#TODO: universal tag lists, i.e. conditions, traits, skills, ages, ranks, ect.  Things that are mostly universal to all formats.

# Name Guidelines

# Common Errors
_by summoner (clownthoughts)_

### Extra (trailing) commas

Trailing commas occur whenever a comma is added after a piece of code that has nothing following, in which JSONS are unable to read the rest of the code and throw errors out. Some examples of trailing commas include:

![Screenshot 2024-04-17 083130](https://github.com/CL0WNTH0UGHTS/Summoners-Clownthoughts-Death-Events/assets/124001594/b41ee9f7-165b-4a60-92bf-4cf4215f4b97)
![Screenshot 2024-04-17 083009](https://github.com/CL0WNTH0UGHTS/Summoners-Clownthoughts-Death-Events/assets/124001594/2daaf497-2239-40a0-b3f6-1ca1014a7dd1)

To fix trailing commas, a good start is to copy what you have added/edited and paste it into `https://jsonlint.com/`. The tool checks if there are any fancy characters (non-ASCII), trailing commas, or missing commas, then directs you and what to remove/add.

![Screenshot 2024-04-17 181501](https://github.com/CL0WNTH0UGHTS/Summoners-Clownthoughts-Death-Events/assets/124001594/85bd9d05-7498-4d32-bdc7-cbe277fe131e)
![Screenshot 2024-04-17 181525](https://github.com/CL0WNTH0UGHTS/Summoners-Clownthoughts-Death-Events/assets/124001594/70fcfdc1-f956-4b40-9fc0-716b9e04e2b2)

### Missing commas

Missing commas occur whenever a comma separating two "keys-values" is deleted or left off, leaving the JSON unable to fully read the code. Some examples include:

![Screenshot 2024-04-17 185427](https://github.com/CL0WNTH0UGHTS/Summoners-Clownthoughts-Death-Events/assets/124001594/a38f0652-b9c7-4a28-a2d2-ae8a80ef7eaf)

To fix missing commas, a good start is to copy what you have added/edited and paste it into `https://jsonlint.com/`. As previously mentioned, the tool checks if there is any issues within the JSON, and notifies if there is any.

![Screenshot 2024-04-17 185356](https://github.com/CL0WNTH0UGHTS/Summoners-Clownthoughts-Death-Events/assets/124001594/4a4f43f0-9733-4f30-b124-63a7f71bd832)


### Non-ASCII characters

Non-ASCII characters (characters not in the American Standard Code for Information Interchange) are often due to fancy quotation marks (“”) or misplaced characters. Some examples include:

![Screenshot 2024-04-17 190152](https://github.com/CL0WNTH0UGHTS/Summoners-Clownthoughts-Death-Events/assets/124001594/1f9cadb6-df9b-437f-93bc-4d2a53bb729d)

To fix or identify non-ASCII characters, a good place to start is to copy what you have added/edited and paste it into `https://jsonlint.com/`. As previously mentioned, the tool checks if there are any issues within the JSON, and notifies if there is any.

![Screenshot 2024-04-17 190457](https://github.com/CL0WNTH0UGHTS/Summoners-Clownthoughts-Death-Events/assets/124001594/a98ee226-e167-4710-9c54-9e1127a04064)

## Error2
With the creation of a pronoun system, all new events going into the official developmental version of ClanGen should be pronoun and verb tagged beforehand, just to make the transition smoother. If, while editing or adding new thoughts to any of the jsons, you boot up the game and notice your thought shows "error2" in place of a pronoun or verb, then there was a misspelling or mis-formatting of the code.



### Pronoun tags
Pronoun tags are the code replacements for singular they/them within the text, as it sets up a framework for custom pronouns to be used instead of ClanGen relying on being gender neutral within the text. The pronouns are represented by {PRONOUN/cat/pronoun}, with cat representing any acronym that can be replaced by a cats name (m_c, r_c, p_l, s_c, etc) and pronoun representing the type of pronouns used (subjective, objective, possessive, etc). If the code was to get messed up in any way (IE misspelling subjective, or doing r_l), then it creates an error2 message within the thought.

![Screenshot 2024-04-17 111107](https://github.com/CL0WNTH0UGHTS/Summoners-Clownthoughts-Death-Events/assets/124001594/16a82903-a1a6-48eb-ac5c-3adae8d665f8)

The best ways to fix this is to first, double check that all the pronouns are properly tagged and rely on copy and pasting the actual filled out versions of the code, or to copy and paste your code into [Clangen Pronoun Tag Tester (cgen-tools.github.io)](https://cgen-tools.github.io/pronoun-tester/), which will show if the thought has an error in the tagging and makes sense given different pronouns


### Verb tags
Verb tags, much similar to pronoun tags, serve to procedurally change verbs to match a cat's chosen pronoun. In ClanGen, they/them is used both singular and plural, thus the text uses verbs that make sense grammatically (are instead of is, were instead of was, or have instead of has), however custom pronouns will need their specific verbs. Consequently, verbs that need to be changed when pronouns are changed, are replaced with {VERB/cat/plural/singular}; cat representing any acronym that can be replaced by a cats name (m_c, r_c, p_l, etc) while plural/singular represent the versions of the verb.

![Screenshot 2024-04-17 211211](https://github.com/CL0WNTH0UGHTS/Summoners-Clownthoughts-Death-Events/assets/124001594/7a2f04b8-1eac-4beb-a126-dce836a2e95f)

The best ways to fix this is to first, double check that all the pronouns are properly tagged and rely on copy and pasting the actual filled out versions of the code ( {VERB/cat/plural/singular} ), or to copy and paste your code into [Clangen Pronoun Tag Tester (cgen-tools.github.io)](https://cgen-tools.github.io/pronoun-tester/), which will show if the thought has an error in the tagging and makes sense given different pronouns
