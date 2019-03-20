# Overview

Invalidation occurs when a user performs an action that conflicts with previous work. The conflicting work is reset/"invalidated", the user is notified, and the work must be redone. 

# Triggers for invalidation

* Previous work is altered because words are changed. 
  * In tW or tN, any word change in a selection invalidates the selection (words changed outside of the selection do not invalidate the check)
    * Example: If `Lord` is changed to `God`. 
  * In Word Alignment, any aligned word that is changed invalidates that word. (A changed original language word invalidates all words aligned to it. A changed target language word invalidates just that word.)
* When a completed check changes to incomplete
  * In Word Alignment, if a verse has been completely aligned and the `Alignment Complete` toggle is on, if a word is then added to a verse, the `Alignment Complete` toggle is switched off and invalidation is triggered. 
* When a token changes
  * In Word Alignment, if a token changes, the word is invalidated. 
    * Example: If an edit changes `give` to `gives`, the word is invalidated. 