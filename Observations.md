Let us consider the 5 dungeon slots: 🇦 🇧 🇨 🇩 🇪.
If a slot is masked, then the 4 other slots can be used to try to predict the masked slot.
This allows us to study the importance of each slot when it comes to predicting the content of another slot.

## Global

To predict the content of slot 🇦, the most important piece of information is contained in the neighboring slot 🇧.

This can be seen in the graph below for which:
- the dataset of solutions had the slot 🇦 masked,
- features 🇧, 🇨, 🇩, and 🇪 are sorted by importance when it comes to predicting the masked slot.

![Image](img/results/predict_A/summary.png)

To predict 🇧, the most important piece of information lies in the slot 🇦, while the other neighboring slot 🇨 is far behind.

![Image](img/results/predict_B/summary.png)

To predict 🇨, info is evenly contained, with more importance to neighboring slots 🇧 and 🇩, especially to 🇧.

![Image](img/results/predict_C/summary.png)

To predict 🇩, info comes uniformly from the other slots, with slightly more importance to neighbors 🇪 and 🇨, respectively.

![Image](img/results/predict_D/summary.png)

To predict 🇪, info is evenly contained, with more importance to **far** slots, respectively 🇨 and 🇦.

![Image](img/results/predict_E/summary.png)

## To predict 🇦

### Using 🇧

![Image](img/results/predict_A/view.png)

```
🇧 :ar: ➡️ 📉 🇦 :vi:
🇧 :wa: ➡️ 📈 🇦 :vi:
🇧 :ma: ➡️ 📈 🇦 :ki:
🇧 :zo: ➡️ 📈 🇦 :vi: & 📉 🇦 :ch:
```