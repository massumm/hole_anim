# 🌀 Black Hole Card Animation – Flutter

A visually engaging Flutter animation where a card smoothly falls into a dynamic black hole. Includes custom clipping, rotation, elevation, and offset-based animations. Perfect for creative UI effects, loading screens, onboarding experiences, and playful interactions.

---

## 🎥 Demo Video


https://github.com/user-attachments/assets/96da4e64-790d-4f5b-8f17-97f80877fff2


---

## 🚀 Features

* Expanding and collapsing black-hole animation
* Smooth card falling motion
* Rotational animation with ease-in-back curve
* Elevation increases for 3D effect
* Custom `Clipper` for arc-shaped clipping
* Two-way animation (forward & reverse)
* Beautiful gradient name card
* Fully customizable structure

---

## 📦 Installation

Add your asset in `pubspec.yaml`:

```yaml
flutter:
  assets:
    - images/hole.png
```

Place your `hole.png` inside:

```
assets/images/hole.png
```

---

## 📂 File Structure

```
lib/
 └── card_hidden_animation_page.dart
assets/
 └── images/hole.png
```

---

## 🧱 Code Breakdown

### ✅ Card Size

Controls the square dimension of the card.

```dart
final cardSize = 150.0;
```

### ✅ Black Hole Size Animation

Controls hole growth using a `Tween` + `AnimationController`.

```dart
Tween<double>(begin: 0, end: 1.5 * cardSize);
```

### ✅ Card Motion Animation

The card moves down, rotates, and increases elevation.

```dart
Tween<double>(begin: 0, end: 2 * cardSize);
```

### ✅ Custom Arc Clipping

Shape for the expandable black hole.

```dart
class BlackHoleClipper extends CustomClipper<Path>
```

### ✅ Buttons

| Button  | Action                   |
| ------- | ------------------------ |
| ➖ Minus | Plays the fall animation |
| ➕ Plus  | Reverses the animation   |

---

## 🎨 Custom Name Card

```dart
NameCard(size: cardSize, elevation: cardElevation)
```

Supports:

* Gradient colors
* Rounded corners
* Dynamic shadows

---

## 🧪 Usage

Push the screen like:

```dart
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (_) => const CardHiddenAnimationPage(),
  ),
);
```

---

## 🛠 Customization

Easily modify:

* Animation durations
* Rotation amount
* Fall distance
* Card colors
* Text inside the card
* Hole graphic
* Curves & easing animations

---

## 📘 Full Code

Full implementation is included directly in `card_hidden_animation_page.dart`.

---

## ❤️ License

You can freely use this in personal and commercial apps.

Credit is appreciated but not required.

---

