# Flower Identifier

Recognises 5 flowers (daisy, dandelion, rose, sunflower, tulip) using transfer learning with MobileNetV2.

## Data
TensorFlow Flowers (3,670 photos, CC BY 2.0; photographer credits in LICENSE.txt inside the download).
http://download.tensorflow.org/example_images/flower_photos.tgz
Photos are NOT included in this repository.

## Results
| Model | Validation accuracy | Test accuracy |
|---|---|---|
| Baseline CNN (from scratch) | 63.6% | 64.8% |
| MobileNetV2, frozen base | 89.3% | – |
| MobileNetV2, fine-tuned | 90.2% | 89.8% |

Chosen confidence threshold: 70% (accuracy on answered photos: 94.5%, share answered: 88%).

## How to run
Open `notebooks/flower_classifier.ipynb` in Google Colab (GPU runtime) and Run all.
App: `pip install -r requirements.txt` then `python app.py`

## Limitations
See [MODEL_CARD.md](MODEL_CARD.md)
