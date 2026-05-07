# AGENTS.md file for WhatsUp IOS app

# Purpose
* Test IOS app to play/learn with directions in IOS

# Target Platforms
* Apple iPhones and iPads with Haptic Touch.
  * Ensure this is covered in the required device capabilities and is noted in the README.md

# Code and libraries
* Use SwiftUI and Apple Swift, no UIKit.

# Usage
* An iOS app that reads live device-motion data from CoreMotion and does the following:
* Place an arrow pointing up when of these axis directions are gravity down:
  * +X, -X, +Y, -Y
* Place a circle in the middle of the screen if any c
  * +Z, -Z
