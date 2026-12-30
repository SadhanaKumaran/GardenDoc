# GardenDoc

A website that does a quick leaf disease check for home gardeners. The model runs in the browser, so photos are not uploaded to a server.

**Live demo:** https://gardendoc.vercel.app/

## Features

- Recognises 38 classes (healthy and diseased leaves) across 14 plants
- Lets the user choose the plant to narrow the result
- Shows "Not sure" when the top score is below 70%
- Gives general care tips

## How it was built

- **Model:** MobileNetV3-Small, fine-tuned with PyTorch in Google Colab
- **Data:** [PlantVillage dataset](https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset) (54,305 colour images), split 80% training and 20% testing
- **Augmentation:** random crops, flips, rotation and colour changes
- **Test accuracy:** 92.07% on the held-out 20%
- **Website:** HTML, CSS, JavaScript and ONNX Runtime Web, hosted on Vercel

## Files

| File | Purpose |
|---|---|
| `index.html` | The website |
| `model.onnx` | The trained model |
| `labels.json` | Class names in training order |

## Limitations

- It works on leaves only, not fruits, cobs or stems.
- It is much weaker on real garden photos than on dataset photos.
- The random split may put similar shots of one leaf in both training and testing, so test accuracy can look higher than real-world accuracy.
- It can be wrong even with a high score.

## Future work

Train with field photos (such as PlantDoc) and add a "not a leaf" class.
