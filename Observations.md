Let us consider the 5 dungeon slots: 🇦 🇧 🇨 🇩 🇪.

If a slot is masked, then the 4 other slots can be used to try to predict the masked slot.
This allows us to study the importance of each slot when it comes to predicting the content of another slot.

## Global

To predict the content of slot 🇦, the most important piece of information is contained by the neighboring slot 🇧.

Similarly, to predict 🇧, the most important piece of information lies in the slot 🇦, while the other neighboring slot 🇨 is far behind.

To predict 🇨, info is evenly contained, with more importance to neighboring slots 🇧 and 🇩, especially to 🇧.

To predict 🇩, info comes rather uniformly from the other slots, with slightly more importance to neighboring slots 🇪 and 🇨, respectively.

To predict 🇪, info is evenly contained, with more importance to **far** slots, respectively 🇨 and 🇦.