# Step by step

Key Legend
_improvements_: stuff not done yet in the code but probably should be. No differentiation of what's coming next just "not done"

**_Merge the "merge" logic into the experience logic and leave "merge" command for the ConveyMeaning function_**

## Misc

**Apply/Remove**: Verbs normally use apply status but if done to the same target using the same decorator with a different verb that verb will gain removal status.

**Decorator Opposites**: Decorators can gain opposite status to other decorators if they are used in a removal verb along with the decorator.

## Actions
1. Collate individual words and split by separators, punctuation and space (wordlist) _possibly pull out separate sentences and comma lists of adjectives or targets_
2. _Search through the observer's context and brand any context in the wordlist as such_
3. _Search through the current place for the place's name, things and personas and brand each word in the wordlist as such_
4. Cut out self-identifiers (I, me, etc)
5. _Search for known verbs by the observer_
6. _If there are no known verbs_ declare the first word a verb no matter what it already is.
7. _If the verb is already an entity but not a known verb make it a new verb and add the entities decorator list to it_
8. _Split wordlist into individual collections "split" by known entity words and the unknown or decorators that precede them_
9. _Isolate and create unknown decorators from known things preceded by unknown words in those collections_
11. Create unknown Things as the last word in any collection
12. Add the new context to the observer
13. Apply _or remove_ decorators to the target based on the verb-decorator logic

**Construction of output**: An action is outputted to observers in white text with a random but not typed in effect as: {0} {1}, Actor, action text

## Speech
1. Collate individual words and split by separators, punctuation and space (wordlist) _possibly pull out separate sentences and comma lists of adjectives or targets_
2. _Search through the observer's context and brand any context in the wordlist as such_
3. _Search through the current place for the place's name, things and personas and brand each word in the wordlist as such_
4. _Search for all Places in the universe and brand those words as such_
5. _For all foreign places mentioned, create a linking context to those places in this place_
6. _For all present entities apply or remove decorators (if decorator is on mentioned thing, remove it otherwise apply)_
7. Cut out self-identifiers (I, me, etc)
8. _Generate a new Place using the target word and convey meaning to it from the actor_

**Construction of output**: Speech is outputted to observers in Blue text normal oriented with a typed-in effect as: {0} says "{1}", Actor, action text