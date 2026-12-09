# Model Card: Flower Identifier

## Model details
- MobileNetV2 (ImageNet pre-trained), transfer learning + fine-tuning of the top 30 layers
- Input: 224 × 224 RGB photo. Output: probabilities for 5 classes (daisy, dandelion, rose, sunflower, tulip)
- Built by: _your name_, _date_

## Intended use
Identifying 5 common garden flowers in clear photos, as a proof of concept for a plant-nursery "snap and identify" shopping feature.

## Not intended for
- Any other plants or flowers
- Deciding whether a plant is safe to eat, touch, or give to pets
- Medical, safety, or any high-stakes decisions

## Training data
TensorFlow Flowers: 3,670 photos, CC BY 2.0. Stratified 70/15/15 train/validation/test split (random_state=42). Augmentation: horizontal flip, small rotation, zoom, contrast (training only).

## Performance
- Test accuracy: __% (baseline CNN from scratch: __%)
- Per-class recall: daisy __, dandelion __, rose __, sunflower __, tulip __
- Threshold: __% → accuracy on answered photos __%, __% of photos answered

## Known limitations
- Knows only 5 classes; will always pick one of them unless the confidence threshold triggers "not sure"
- Mistakes mainly: _(fill from your error analysis, e.g. roses vs tulips, multiple flowers in one photo, small/distant flowers)_
- Not tested on photos far from the training style (night, heavy filters, drawings)

## Ethical considerations
- Dataset photos are CC BY 2.0; credit the photographers when republishing any photo
- Uploaded photos may contain people or private places; the app should not store them

## How to report problems
_Your email or GitHub issues link_
