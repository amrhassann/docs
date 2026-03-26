# Tabby SDK Integration Guide

This guide explains how to integrate the official `tabby_flutter_inapp_sdk` for promo banners and checkout snippets.

## 1. Installation

Add the following to your `pubspec.yaml`:

```yaml
dependencies:
  tabby_flutter_inapp_sdk: ^1.11.0
```

## 2. Global Initialization

Initialize the SDK in your `main.dart` or before using any Tabby widgets:

```dart
import 'package:tabby_flutter_inapp_sdk/tabby_flutter_inapp_sdk.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  TabbySDK().setup(withApiKey: 'YOUR_PUBLIC_KEY');
  runApp(const MyApp());
}
```

## 3. Widget Implementation

Use `TabbyProductPageSnippet` for both promotional banners and checkout cards. 

Example `TabbyPromoWidget`:

```dart
class TabbyPromoWidget extends StatefulWidget {
  final double price;
  final String lang; // 'ar' or 'en'
  final String merchantCode;
  final String publicKey;

  const TabbyPromoWidget({
    required this.price,
    required this.lang,
    required this.merchantCode,
    required this.publicKey,
  });

  @override
  State<TabbyPromoWidget> createState() => _TabbyPromoWidgetState();
}

class _TabbyPromoWidgetState extends State<TabbyPromoWidget> {
  static bool _isInitialized = false;

  @override
  void initState() {
    super.initState();
    // Initialize Tabby SDK only once
    if (!_isInitialized && widget.publicKey.isNotEmpty) {
      try {
        TabbySDK().setup(withApiKey: widget.publicKey);
        _isInitialized = true;
      } catch (e) {
        // Handle potential initialization error
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    // If public key or merchant code are missing, return empty
    if (widget.publicKey.isEmpty || widget.merchantCode.isEmpty) {
      return const SizedBox();
    }

    final tabbyLang = widget.lang == 'ar' ? Lang.ar : Lang.en;

    return TabbyProductPageSnippet(
      price: widget.price,
      currency: Currency.sar,
      lang: tabbyLang,
      merchantCode: widget.merchantCode,
      apiKey: widget.publicKey,
    );
  }
}
```

## 4. Android Configuration (CRITICAL)

To ensure the widget works correctly in **Release Mode (APK)**, you MUST perform these steps:

### A. Enable Cleartext Traffic
In `android/app/src/main/AndroidManifest.xml`, add `android:usesCleartextTraffic="true"` to the `<application>` tag:

```xml
<application
    ...
    android:usesCleartextTraffic="true">
```

### B. Add Proguard Rules
If minification is enabled (`minifyEnabled true` in `build.gradle`), create/update `android/app/proguard-rules.pro` with:

```proguard
-keep class com.pichillilorenzo.flutter_inappwebview.** { *; }
-keep class com.pichillilorenzo.flutter_inappwebview_android.** { *; }
-keep class ai.tabby.** { *; }
-keepattributes *Annotation*, SourceFile, LineNumberTable
-keep public class * extends android.webkit.WebViewClient
-keep public class * extends android.webkit.WebChromeClient
-keepattributes JavascriptInterface
-keepclassmembers class * {
    @android.webkit.JavascriptInterface <methods>;
}
```

## 5. Usage in Screens

Simply place the widget where needed:

```dart
TabbyPromoWidget(
  price: 1500.0,
  lang: 'ar',
  publicKey: 'pk_...',
  merchantCode: '...',
)
```
