# Model Card: Flower Identifier

## Model details
- MobileNetV2 (ImageNet pre-trained), transfer learning + fine-tuning of the top 30 layers
- Input: 224 × 224 RGB photo. Output: probabilities for 5 classes (daisy, dandelion, rose, sunflower, tulip)
- Built by: Bhavasudhan.S, 08/11/2026

## Intended use
Identifying 5 common garden flowers in clear photos, as a proof of concept for a plant-nursery "snap and identify" shopping feature.

## Not intended for
- Any other plants or flowers
- Deciding whether a plant is safe to eat, touch, or give to pets
- Medical, safety, or any high-stakes decisions

## Training data
TensorFlow Flowers: 3,670 photos, CC BY 2.0. Stratified 70/15/15 train/validation/test split (random_state=42): 2,569 train, 550 validation, 551 test photos. Augmentation: horizontal flip, small rotation, zoom, contrast (training only).

## Performance
- Test accuracy: 89.8% (baseline CNN from scratch: 64.8%)
- Per-class recall: daisy 0.947, dandelion 0.904, rose 0.885, sunflower 0.886, tulip 0.875
- Threshold: 70% → accuracy on answered photos 94.5%, 88% of photos answered

## Known limitations
- Knows only 5 classes; will always pick one of them unless the confidence threshold triggers "not sure"
- Mistakes mainly: roses vs tulips (18 of 56 test mistakes), and sunflowers and dandelions wrongly called daisy (17 of 56); typical causes are bouquets or several flowers in one photo, extreme close-ups of part of a flower, unusual colours or black-and-white photos, and some doubtful labels (for example a rose-patterned teacup)
- Not tested on photos far from the training style (night, heavy filters, drawings). A single non-flower test photo (a misty road) scored 58.8% for "roses", below the 70% threshold, but non-flowers can still score above the threshold

## Ethical considerations
- Dataset photos are CC BY 2.0; credit the photographers when republishing any photo
- Uploaded photos may contain people or private places; the app should not store them


