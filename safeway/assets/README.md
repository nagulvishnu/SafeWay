# SafeWay Assets

This directory contains all the static assets used by the SafeWay mobile application.

## Directory Structure

```
assets/
├── animations/     # Lottie animation files
├── icons/          # App icons and UI icons
├── images/         # Static images and illustrations
├── models/         # TensorFlow Lite models
└── README.md       # This file
```

## Required Assets

### Animations (Lottie JSON)
- `safeway_logo.json` - Main logo animation for splash screen
- `emergency.json` - Emergency alert animation
- `emergency_alert.json` - Volunteer notification animation

### Icons (PNG/SVG)
- `user_location.png` - User location marker on map
- `volunteer.png` - Volunteer location marker on map
- `emergency.png` - Emergency incident marker on map
- `crime.png` - Crime incident marker on map
- `app_icon.png` - Main application icon (512x512)
- `notification_icon.png` - Push notification icon

### Images
- `onboarding_1.png` - First onboarding screen illustration
- `onboarding_2.png` - Second onboarding screen illustration
- `onboarding_3.png` - Third onboarding screen illustration
- `safety_tips_bg.png` - Safety tips background image

### ML Models (TensorFlow Lite)
- `scream_detection.tflite` - Audio classification model for scream detection
- `labels.txt` - Model labels file (if required)

## Asset Guidelines

### Images
- Use PNG format for icons and illustrations
- Use JPEG format for photographs
- Optimize for mobile (compress without quality loss)
- Provide multiple resolutions if needed (@2x, @3x)

### Icons
- Use Material Design icons as base
- Ensure good contrast and visibility
- Size appropriately for intended use
- Provide both light and dark theme variants if needed

### Animations
- Use Lottie format for smooth, scalable animations
- Keep file sizes small (< 100KB)
- Optimize for mobile performance
- Test on various devices and screen sizes

### ML Models
- Use TensorFlow Lite format (.tflite)
- Optimize for mobile inference
- Test accuracy and performance
- Include model metadata and version info

## Adding New Assets

1. Place files in appropriate subdirectory
2. Update `pubspec.yaml` to include new assets
3. Use consistent naming conventions
4. Document purpose and usage in comments
5. Test on both iOS and Android platforms

## Optimization Tips

- Use tools like TinyPNG for image compression
- Consider using vector formats (SVG) for simple icons
- Implement lazy loading for large assets
- Cache assets locally when possible
- Use appropriate image formats (WebP for better compression)

## Legal Considerations

- Ensure all assets have proper licenses
- Credit original creators when required
- Consider trademark implications for logos
- Follow platform guidelines for app icons
- Respect copyright and intellectual property rights
