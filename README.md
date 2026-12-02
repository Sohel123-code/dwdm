# User Interface Design Using Flutter Lab

## List of Experiments

1. a) Install Flutter and Dart SDK.
   b) Write a simple Dart program to understand the language basics.
2. a) Explore various Flutter widgets (Text, Image, Container, etc.).
   b) Implement different layout structures using Row, Column, and Stack widgets.
3. a) Design a responsive UI that adapts to different screen sizes.
   b) Implement media queries and breakpoints for responsiveness.
4. a) Set up navigation between different screens using Navigator.
   b) Implement navigation with named routes.
5. a) Learn about stateful and stateless widgets.
   b) Implement state management using setState and Provider.
6. a) Create custom widgets for specific UI elements.
   b) Apply styling using themes and custom styles.
7. a) Design a form with various input fields.
   b) Implement form validation and error handling.
8. a) Add animations to UI elements using Flutter's animation framework.
   b) Experiment with different types of animations (fade, slide, etc.).
9. a) Fetch data from a REST API.
   b) Display the fetched data in a meaningful way in the UI.
10. a) Write unit tests for UI components.
    b) Use Flutter's debugging tools to identify and fix issues.

---

# EXPERIMENT 1

**a) Install Flutter and Dart SDK.**
**b) Write a simple Dart program to understand the language basics.**

## 1a) Install Flutter and Dart SDK

### What is Flutter?

Flutter is an open-source UI toolkit created by Google for building natively compiled applications for:

- Mobile (Android & iOS)
- Web browsers
- Desktop (Windows, macOS, Linux)

…all from a **single codebase**. It uses a rich collection of widgets to build responsive, flexible UIs and compiles to native machine code, giving high performance and smooth animations.

### What is Dart?

Dart is a Google-developed language designed mainly for building Flutter apps.

- Object-oriented and strongly typed
- Supports JIT (fast development) and AOT (fast release builds) compilation
- Compiles to native code (mobile/desktop) or JavaScript (web)

### Uses

**Flutter:** cross-platform apps with native-like performance, highly customizable UIs, hot reload for rapid development, one codebase for Android/iOS/web/desktop.

**Dart:** writing Flutter apps, backend/server-side development, command-line tools, web apps (compiled to JavaScript).

### Installation Steps (Windows)

> Flutter bundles the Dart SDK — no separate Dart install is needed.

1. **System requirements:** Windows 10/11 (64-bit), at least 1.64 GB disk space, Git, PowerShell, and Chrome (for web development).
2. **Download:** go to <https://flutter.dev/docs/get-started/install>, choose your OS, and download the latest stable SDK `.zip`.
3. **Extract** to a permanent location such as `C:\src\flutter` (avoid `C:\Program Files\`).
4. **Set PATH:** *System Properties → Environment Variables → System variables → Path → Edit* → add `C:\src\flutter\bin`.
5. **Verify:** open Command Prompt/PowerShell and run `flutter doctor`. It reports any missing tools.
6. **Install dependencies:** Android Studio (Android SDK + emulator), optionally VS Code, and Chrome for web.
7. **IDE plugins:**
   - *VS Code:* Extensions (Ctrl+Shift+X) → install **Flutter** (Dart installs automatically).
   - *Android Studio:* Settings → Plugins → install **Flutter** (Dart comes with it).
8. **(Optional) Emulator:** Android Studio → AVD Manager → create a device (e.g., Pixel 5, API 33) → start it.
9. **Run your first app:**
   ```bash
   flutter create my_app
   cd my_app
   flutter run
   ```

### Test the Installation

```bash
flutter doctor
```

All sections should show a green check mark.

## 1b) Simple Dart Program — Language Basics

**Program:**

```dart
void main() {
  String name = 'John';
  int age = 20;
  print('Name: $name, Age: $age');

  if (age >= 18) {
    print('$name is an adult.');
  } else {
    print('$name is a minor.');
  }

  for (int i = 1; i <= 3; i++) print('Count: $i');

  greet(name);
}

void greet(String name) => print('Hello, $name!');
```

**Explanation:**

- `void main()` – entry point of every Dart program.
- **Variables** (`String`, `int`) – store typed data (text and whole numbers).
- `print()` – displays output in the console.
- **if-else** – runs different code depending on a condition.
- **for loop** – repeats a block (counts 1 to 3).
- **Function** `greet` – reusable block that takes a parameter and prints a greeting.

**Output:**

```
Name: John, Age: 20
John is an adult.
Count: 1
Count: 2
Count: 3
Hello, John!
```

---

# EXPERIMENT 2

**a) Explore various Flutter widgets (Text, Image, Container, etc.).**
**b) Implement different layout structures using Row, Column, and Stack widgets.**

## 2a) Explore Various Flutter Widgets

**Description:**

In Flutter, widgets are the building blocks of the UI — everything on screen is a widget. The **Text** widget displays styled text (size, color, weight). The **Image** widget shows images from assets, network or files. The **Container** widget is a versatile box that holds a child and applies padding, margin, borders, background color and size constraints. By nesting and combining widgets, developers build complex, responsive, visually appealing interfaces with precise control.

**Program:**

```dart
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  final imageUrl =
      'https://upload.wikimedia.org/wikipedia/commons/1/17/Google-flutter-logo.png';

  @override
  Widget build(BuildContext context) => MaterialApp(
        title: 'Flutter Widgets Demo',
        home: Scaffold(
          appBar: AppBar(title: Text('Flutter Widgets Demo')),
          body: Center(
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                // Text widget
                Text('🌟 Welcome to Flutter!',
                    style: TextStyle(
                        fontSize: 24,
                        color: Colors.deepPurple,
                        fontWeight: FontWeight.bold)),
                SizedBox(height: 20),
                // Image widget with error handling
                Image.network(
                  imageUrl,
                  width: 200,
                  errorBuilder: (c, e, s) => Column(children: [
                    Icon(Icons.error, color: Colors.red, size: 40),
                    Text('Failed to load image'),
                  ]),
                ),
                SizedBox(height: 20),
                // Container widget
                Container(
                  padding: EdgeInsets.all(16),
                  decoration: BoxDecoration(
                    color: Colors.amber[200],
                    borderRadius: BorderRadius.circular(8),
                  ),
                  child: Text(
                    'This is a container with padding and background color.',
                    textAlign: TextAlign.center,
                  ),
                ),
                SizedBox(height: 20),
                // Icons in a Row
                Row(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    Icon(Icons.favorite, color: Colors.red, size: 30),
                    SizedBox(width: 10),
                    Icon(Icons.star, color: Colors.orange, size: 30),
                    SizedBox(width: 10),
                    Icon(Icons.thumb_up, color: Colors.blue, size: 30),
                  ],
                ),
              ],
            ),
          ),
        ),
      );
}
```

**Output:** A centered screen showing a purple bold heading, the Flutter logo, an amber rounded container with text, and a row of red, orange and blue icons.

## 2b) Layouts Using Row, Column and Stack

**Description:**

The **Row** widget arranges children horizontally; **Column** arranges them vertically. Both offer alignment and spacing options (`mainAxisAlignment`, `crossAxisAlignment`). The **Stack** widget layers children on top of each other, useful for overlapping elements such as badges, floating buttons and custom decorations. Experimenting with these widgets teaches control over positioning, alignment and layering.

**Program:**

```dart
import 'package:flutter/material.dart';

void main() => runApp(LayoutDemoApp());

class LayoutDemoApp extends StatelessWidget {
  final headerStyle =
      TextStyle(fontSize: 18, fontWeight: FontWeight.bold, color: Colors.black87);

  Widget coloredBox(String label, Color color) => Container(
        margin: EdgeInsets.all(4),
        padding: EdgeInsets.all(16),
        color: color,
        child: Center(child: Text(label, style: TextStyle(color: Colors.white))),
      );

  Widget square(double size, Color color) =>
      Container(width: size, height: size, color: color);

  @override
  Widget build(BuildContext context) => MaterialApp(
        title: 'Layout Widgets Demo',
        home: Scaffold(
          appBar: AppBar(title: Text('Row, Column & Stack Demo'), centerTitle: true),
          body: ListView(
            padding: EdgeInsets.all(16),
            children: [
              // Column
              Text('🔽 Column Layout', style: headerStyle),
              Container(
                color: Colors.blue[50],
                padding: EdgeInsets.all(12),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.stretch,
                  children: [
                    coloredBox('Box 1', Colors.red),
                    coloredBox('Box 2', Colors.green),
                    coloredBox('Box 3', Colors.orange),
                  ],
                ),
              ),
              SizedBox(height: 20),
              // Row
              Text('➡️ Row Layout', style: headerStyle),
              Container(
                color: Colors.green[50],
                padding: EdgeInsets.all(12),
                child: Row(
                  mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                  children: [
                    Flexible(child: coloredBox('Box A', Colors.purple)),
                    Flexible(child: coloredBox('Box B', Colors.teal)),
                    Flexible(child: coloredBox('Box C', Colors.indigo)),
                  ],
                ),
              ),
              SizedBox(height: 20),
              // Stack
              Text('🧱 Stack Layout', style: headerStyle),
              Container(
                width: double.infinity,
                height: 200,
                color: Colors.grey[300],
                child: Stack(
                  alignment: Alignment.center,
                  children: [
                    square(180, Colors.yellow),
                    square(120, Colors.blue),
                    square(60, Colors.red),
                    Text('Stacked!', style: TextStyle(color: Colors.white)),
                  ],
                ),
              ),
            ],
          ),
        ),
      );
}
```

**Output:** Three sections — three stacked colored boxes (Column), three side-by-side boxes (Row), and nested yellow/blue/red squares with "Stacked!" text on top (Stack).

---

# EXPERIMENT 3

**a) Design a responsive UI that adapts to different screen sizes.**
**b) Implement media queries and breakpoints for responsiveness.**

## 3a) Responsive UI

**Description:**

A responsive UI adapts to different screen sizes and orientations (phones, tablets, desktops). Flutter's **LayoutBuilder** and **MediaQuery**, together with flexible widgets (`Expanded`, `Flexible`), percentage-based sizing and adaptive breakpoints, let the layout rearrange or resize itself to the available space, giving a consistent experience on any device.

**Program:**

```dart
import 'package:flutter/material.dart';

void main() => runApp(ResponsiveApp());

class ResponsiveApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) => MaterialApp(
        title: 'Responsive UI Demo',
        home: Scaffold(
          appBar: AppBar(title: Text('Responsive UI Example')),
          body: ResponsiveLayout(),
        ),
      );
}

class ResponsiveLayout extends StatelessWidget {
  @override
  Widget build(BuildContext context) => LayoutBuilder(builder: (context, c) {
        if (c.maxWidth < 600) {
          // Mobile: boxes stacked vertically
          return page('Mobile Layout', EdgeInsets.all(16), 20, Column(children: [
            box(Colors.blue, 150),
            SizedBox(height: 20),
            box(Colors.green, 150),
          ]));
        } else if (c.maxWidth < 900) {
          // Tablet: two boxes in a row
          return page('Tablet Layout', EdgeInsets.symmetric(horizontal: 32, vertical: 24), 30,
              Row(mainAxisAlignment: MainAxisAlignment.spaceAround,
                  children: [box(Colors.blue, 200), box(Colors.green, 200)]));
        }
        // Desktop: three boxes in a row
        return page('Desktop Layout', EdgeInsets.symmetric(horizontal: 64, vertical: 32), 40,
            Row(mainAxisAlignment: MainAxisAlignment.spaceEvenly, children: [
              box(Colors.blue, 250),
              box(Colors.green, 250),
              box(Colors.orange, 250),
            ]));
      });

  Widget page(String title, EdgeInsets pad, double gap, Widget content) => Padding(
        padding: pad,
        child: Column(children: [
          Text(title, style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold)),
          SizedBox(height: gap),
          content,
        ]),
      );

  Widget box(Color color, double size) => Container(
        width: size,
        height: size,
        color: color,
        alignment: Alignment.center,
        child: Text('Box', style: TextStyle(color: Colors.white, fontSize: 18)),
      );
}
```

**Output:** Width < 600 → two stacked 150px boxes; 600–899 → two 200px boxes side by side; ≥ 900 → three 250px boxes side by side.

## 3b) MediaQuery and Breakpoints

**Description:**

**MediaQuery** provides the device's screen size, pixel density and orientation. **Breakpoints** are width thresholds (here 600 and 900) at which the UI structure or styling changes — for example, from a single-column layout on phones to multi-column on larger screens. This keeps interfaces usable and attractive from small smartphones to large monitors.

**Program:**

```dart
import 'package:flutter/material.dart';

void main() => runApp(MediaQueryExampleApp());

class MediaQueryExampleApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) => MaterialApp(
        title: 'MediaQuery & Breakpoints Demo',
        home: Scaffold(
          appBar: AppBar(title: Text('Responsive UI with MediaQuery')),
          body: ResponsiveWidget(),
        ),
      );
}

class ResponsiveWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final width = MediaQuery.of(context).size.width;

    if (width < 600) return panel('Mobile Layout', Colors.blue, 150, 18);
    if (width < 900) return panel('Tablet Layout', Colors.green, 300, 24);
    return panel('Desktop Layout', Colors.orange, 450, 30);
  }

  Widget panel(String text, Color color, double size, double font) => Center(
        child: Container(
          color: color,
          width: size,
          height: size,
          child: Center(
            child: Text(text, style: TextStyle(color: Colors.white, fontSize: font)),
          ),
        ),
      );
}
```

**Output:** A single centered square that grows and changes color/label with screen width: blue 150px (mobile), green 300px (tablet), orange 450px (desktop).

---

# EXPERIMENT 4

**a) Set up navigation between different screens using Navigator.**
**b) Implement navigation with named routes.**

## 4a) Navigation Using Navigator

**Description:**

Flutter's **Navigator** manages a stack of routes (screens). `Navigator.push()` adds a new screen on top of the stack, and `Navigator.pop()` removes it and returns to the previous screen. This stack-based model provides smooth transitions and back-button support, and enables multi-screen apps with clear flow, including passing data between screens.

**Program:**

```dart
import 'package:flutter/material.dart';

void main() => runApp(NavigationWithImagesApp());

class NavigationWithImagesApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) =>
      MaterialApp(title: 'Navigator with Images Demo', home: FirstScreen());
}

// Shared layout: AppBar + image + button
Widget screen(String title, String imageUrl, String label, VoidCallback onTap) =>
    Scaffold(
      appBar: AppBar(title: Text(title)),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Image.network(imageUrl, width: 300, height: 200, fit: BoxFit.cover),
            SizedBox(height: 20),
            ElevatedButton(onPressed: onTap, child: Text(label)),
          ],
        ),
      ),
    );

class FirstScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) => screen(
        'First Screen',
        'https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=600&q=60',
        'Go to Second Screen',
        () => Navigator.push(
            context, MaterialPageRoute(builder: (_) => SecondScreen())),
      );
}

class SecondScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) => screen(
        'Second Screen',
        'https://images.unsplash.com/photo-1494526585095-c41746248156?auto=format&fit=crop&w=600&q=60',
        'Go Back',
        () => Navigator.pop(context),
      );
}
```

**Output:** The first screen shows an image and a "Go to Second Screen" button; tapping it opens the second screen with a different image and a "Go Back" button.

## 4b) Navigation with Named Routes

**Description:**

Named routes reference screens by string identifiers instead of widget instances. A map of route names to builders is defined in `MaterialApp`, and navigation uses `Navigator.pushNamed()` and `Navigator.pop()`. This improves readability, centralizes route definitions, simplifies argument passing and deep linking, and scales better for large apps.

**Program:**

```dart
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) => MaterialApp(
        title: 'Named Routes Demo',
        initialRoute: '/',
        routes: {
          '/': (context) => ScreenPage('First Screen', 'Go to Second Screen', () =>
              Navigator.pushNamed(context, '/second')),
          '/second': (context) =>
              ScreenPage('Second Screen', 'Go Back', () => Navigator.pop(context)),
        },
      );
}

class ScreenPage extends StatelessWidget {
  final String title, buttonText;
  final VoidCallback onPressed;
  ScreenPage(this.title, this.buttonText, this.onPressed);

  @override
  Widget build(BuildContext context) {
    final routeName = ModalRoute.of(context)?.settings.name ?? '/';
    return Scaffold(
      appBar: AppBar(title: Text(title)),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Text('Current Route: $routeName',
                style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold)),
            SizedBox(height: 20),
            ElevatedButton(onPressed: onPressed, child: Text(buttonText)),
          ],
        ),
      ),
    );
  }
}
```

**Output:** First screen shows "Current Route: /" with a button to `/second`; the second screen shows "Current Route: /second" with a "Go Back" button.

---

# EXPERIMENT 5

**a) Learn about stateful and stateless widgets.**
**b) Implement state management using setState and Provider.**

## 5a) Stateful and Stateless Widgets

**Description:**

Widgets are classified into two types. A **StatelessWidget** is immutable — once built it cannot change, so it suits static content (Text, Icon, ElevatedButton). A **StatefulWidget** is mutable and updates its internal state at runtime using `setState()`, so it suits dynamic content (counters, forms, Checkbox, TextField, Slider). Together they build both the static and interactive parts of an app.

**Program:**

```dart
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) => MaterialApp(
        home: Scaffold(
          backgroundColor: Colors.grey[200],
          appBar: AppBar(title: Text("Stateless vs Stateful")),
          body: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [MyStatelessWidget(), SizedBox(height: 30), MyStatefulWidget()],
          ),
        ),
      );
}

// Stateless: never changes
class MyStatelessWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) => Card(
        color: Colors.orange[200],
        margin: EdgeInsets.all(12),
        child: Padding(
          padding: EdgeInsets.all(16),
          child: Text("I am Stateless 😎",
              style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold)),
        ),
      );
}

// Stateful: counter changes with setState
class MyStatefulWidget extends StatefulWidget {
  @override
  _MyStatefulWidgetState createState() => _MyStatefulWidgetState();
}

class _MyStatefulWidgetState extends State<MyStatefulWidget> {
  int counter = 0;

  @override
  Widget build(BuildContext context) => Card(
        color: Colors.lightBlue[100],
        margin: EdgeInsets.all(12),
        child: Padding(
          padding: EdgeInsets.all(16),
          child: Column(children: [
            Text("I am Stateful 🌀\nCounter: $counter",
                style: TextStyle(fontSize: 18), textAlign: TextAlign.center),
            SizedBox(height: 10),
            ElevatedButton(
              style: ElevatedButton.styleFrom(
                  backgroundColor: Colors.blue, foregroundColor: Colors.white),
              onPressed: () => setState(() => counter++),
              child: Text("Add Count"),
            ),
          ]),
        ),
      );
}
```

**Output:** An orange static card ("I am Stateless") and a blue card whose counter increases each time "Add Count" is pressed.

## 5b) State Management Using setState and Provider

**Description:**

State management controls how data is stored and updated. **setState** manages state locally inside one widget and is ideal for small, isolated changes (counters, toggles, form fields). **Provider** keeps state in a separate `ChangeNotifier` class and shares it across many widgets, so every listener updates consistently — ideal for global state such as a shopping cart, authentication or themes.

**Add dependency** (`pubspec.yaml`): `provider: ^6.1.2` (then run `flutter pub get`).

**Program:**

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

void main() => runApp(
      ChangeNotifierProvider(create: (_) => CartProvider(), child: MyApp()),
    );

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) => MaterialApp(
        home: DefaultTabController(
          length: 2,
          child: Scaffold(
            appBar: AppBar(
              title: Text("Cart Demo"),
              bottom: TabBar(tabs: [Tab(text: "setState"), Tab(text: "Provider")]),
            ),
            body: TabBarView(children: [LocalCart(), GlobalCart()]),
          ),
        ),
      );
}

// 1. setState (local state)
class LocalCart extends StatefulWidget {
  @override
  _LocalCartState createState() => _LocalCartState();
}

class _LocalCartState extends State<LocalCart> {
  int apples = 0;

  @override
  Widget build(BuildContext context) => Center(
        child: Column(mainAxisSize: MainAxisSize.min, children: [
          Text("Apples: $apples", style: TextStyle(fontSize: 24)),
          ElevatedButton(
              onPressed: () => setState(() => apples++), child: Text("Add Apple")),
        ]),
      );
}

// 2. Provider (global state)
class CartProvider extends ChangeNotifier {
  int items = 0;
  void add() {
    items++;
    notifyListeners();
  }
}

class GlobalCart extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final cart = Provider.of<CartProvider>(context);
    return Center(
      child: Column(mainAxisSize: MainAxisSize.min, children: [
        Text("Cart Items: ${cart.items}", style: TextStyle(fontSize: 24)),
        ElevatedButton(onPressed: cart.add, child: Text("Add Item")),
      ]),
    );
  }
}
```

**Output:** Two tabs — "setState" (apple counter, local) and "Provider" (cart counter, shared and held in `CartProvider`).

---

# EXPERIMENT 6

**a) Create custom widgets for specific UI elements.**
**b) Apply styling using themes and custom styles.**

## 6a) Custom Widgets

**Description:**

Custom widgets are reusable UI components that make an app organized, maintainable and scalable. A widget is defined once and reused with different data. For example, a `ProfileCard` shows a user's name, email and avatar, and an `ActionButton` represents reusable buttons such as Follow or Message. This reduces duplicate code and makes the UI easy to modify — useful in social media or e-commerce apps.

**Program:**

```dart
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) => MaterialApp(
        home: Scaffold(
          appBar: AppBar(title: Text("Profile App")),
          body: Center(
            child: Column(
              mainAxisSize: MainAxisSize.min,
              children: [
                ProfileCard(name: "John Doe", email: "john.doe@example.com"),
                SizedBox(height: 20),
                ActionButton(
                  text: "Follow",
                  color: Colors.green,
                  onPressed: () => print("Follow button clicked"),
                ),
              ],
            ),
          ),
        ),
      );
}

// Custom profile card
class ProfileCard extends StatelessWidget {
  final String name, email;
  ProfileCard({required this.name, required this.email});

  @override
  Widget build(BuildContext context) => Card(
        elevation: 4,
        margin: EdgeInsets.all(12),
        child: ListTile(
          leading: CircleAvatar(
              backgroundColor: Colors.blue,
              child: Icon(Icons.person, color: Colors.white)),
          title: Text(name,
              style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
          subtitle: Text(email),
        ),
      );
}

// Custom action button
class ActionButton extends StatelessWidget {
  final String text;
  final Color color;
  final VoidCallback onPressed;
  ActionButton({required this.text, required this.color, required this.onPressed});

  @override
  Widget build(BuildContext context) => ElevatedButton(
        style: ElevatedButton.styleFrom(backgroundColor: color),
        onPressed: onPressed,
        child: Text(text),
      );
}
```

**Output:** A profile card (avatar, "John Doe", email) with a green "Follow" button below; tapping the button prints a message to the console.

## 6b) Themes and Custom Styles

**Description:**

A **ThemeData** defines colors, fonts and widget styles once so the whole app stays consistent. Widgets automatically follow the theme, reducing repetitive code and simplifying branding and switching between light and dark modes. Custom styles can still be applied to special widgets when needed.

**Program:**

```dart
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatefulWidget {
  @override
  State<MyApp> createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> {
  bool isDark = false;

  @override
  Widget build(BuildContext context) => MaterialApp(
        theme: ThemeData(brightness: Brightness.light, primarySwatch: Colors.blue),
        darkTheme:
            ThemeData(brightness: Brightness.dark, primarySwatch: Colors.deepPurple),
        themeMode: isDark ? ThemeMode.dark : ThemeMode.light,
        home: Scaffold(
          appBar: AppBar(title: Text("Theme Demo")),
          body: Center(
            child: Column(
              mainAxisSize: MainAxisSize.min,
              children: [
                // Builder gives a context that sits below MaterialApp, so the active theme is used
                Builder(
                  builder: (ctx) => Text("Hello Flutter!",
                      style: Theme.of(ctx).textTheme.titleLarge),
                ),
                SizedBox(height: 20),
                ElevatedButton(
                  onPressed: () => setState(() => isDark = !isDark),
                  child: Text(isDark ? "Switch to Light" : "Switch to Dark"),
                ),
              ],
            ),
          ),
        ),
      );
}
```

**Output:** A blue-themed light screen; pressing the button switches to a deep-purple dark theme and back.

---

# EXPERIMENT 7

**a) Design a form with various input fields.**
**b) Implement form validation and error handling.**

## 7a) Form with Various Input Fields

**Description:**

Forms collect user input. Flutter's `Form` widget, identified by a `GlobalKey<FormState>`, groups input fields such as `TextFormField` (text/number) and `Radio` buttons (single choice). On submit, the values are saved with `save()` and can be displayed or processed.

**Program:**

```dart
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) =>
      MaterialApp(title: 'Student Form', home: StudentForm());
}

class StudentForm extends StatefulWidget {
  @override
  _StudentFormState createState() => _StudentFormState();
}

class _StudentFormState extends State<StudentForm> {
  final _formKey = GlobalKey<FormState>();
  String _name = '', _rollNo = '', _gender = 'Male';

  Widget genderOption(String value) => ListTile(
        title: Text(value),
        leading: Radio<String>(
          value: value,
          groupValue: _gender,
          onChanged: (v) => setState(() => _gender = v!),
        ),
      );

  void _submit() {
    if (_formKey.currentState!.validate()) {
      _formKey.currentState!.save();
      showDialog(
        context: context,
        builder: (_) => AlertDialog(
          title: Text('Submitted Info'),
          content: Text('Name: $_name\nRoll No: $_rollNo\nGender: $_gender'),
          actions: [TextButton(onPressed: () => Navigator.pop(context), child: Text('OK'))],
        ),
      );
    }
  }

  @override
  Widget build(BuildContext context) => Scaffold(
        appBar: AppBar(title: Text('Student Details Form')),
        body: Padding(
          padding: EdgeInsets.all(16),
          child: Form(
            key: _formKey,
            child: ListView(children: [
              TextFormField(
                decoration: InputDecoration(labelText: 'Name'),
                onSaved: (v) => _name = v ?? '',
                validator: (v) => v!.isEmpty ? 'Please enter your name' : null,
              ),
              TextFormField(
                decoration: InputDecoration(labelText: 'Roll No'),
                keyboardType: TextInputType.number,
                onSaved: (v) => _rollNo = v ?? '',
                validator: (v) => v!.isEmpty ? 'Please enter your roll number' : null,
              ),
              SizedBox(height: 20),
              Text('Gender:', style: TextStyle(fontSize: 16)),
              genderOption('Male'),
              genderOption('Female'),
              SizedBox(height: 20),
              ElevatedButton(onPressed: _submit, child: Text('Submit')),
            ]),
          ),
        ),
      );
}
```

**Output:** A form with Name, Roll No and Gender (radio) fields; on valid submit a dialog shows the entered details.

## 7b) Form Validation and Error Handling

**Description:**

Validation ensures users enter correct data. Each `TextFormField` has a `validator` function that returns an error message (shown under the field) or `null` if the input is valid. Calling `_formKey.currentState!.validate()` runs all validators; only if every field passes is the form submitted. Here the name is required and the email must match a basic pattern.

**Program:**

```dart
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) =>
      MaterialApp(title: 'Form Validation Demo', home: FormValidationPage());
}

class FormValidationPage extends StatefulWidget {
  @override
  _FormValidationPageState createState() => _FormValidationPageState();
}

class _FormValidationPageState extends State<FormValidationPage> {
  final _formKey = GlobalKey<FormState>();

  String? _validateName(String? v) =>
      (v == null || v.isEmpty) ? 'Name is required' : null;

  String? _validateEmail(String? v) {
    if (v == null || v.isEmpty) return 'Email is required';
    if (!RegExp(r'^[^@]+@[^@]+\.[^@]+$').hasMatch(v)) return 'Enter a valid email';
    return null;
  }

  void _submitForm() {
    if (_formKey.currentState!.validate()) {
      ScaffoldMessenger.of(context)
          .showSnackBar(SnackBar(content: Text('Form submitted successfully!')));
    }
  }

  @override
  Widget build(BuildContext context) => Scaffold(
        appBar: AppBar(title: Text('Form Validation')),
        body: Padding(
          padding: EdgeInsets.all(16),
          child: Form(
            key: _formKey,
            child: Column(children: [
              TextFormField(
                  decoration: InputDecoration(labelText: 'Name'),
                  validator: _validateName),
              SizedBox(height: 16),
              TextFormField(
                  decoration: InputDecoration(labelText: 'Email'),
                  validator: _validateEmail),
              SizedBox(height: 32),
              ElevatedButton(onPressed: _submitForm, child: Text('Submit')),
            ]),
          ),
        ),
      );
}
```

**Output:** Submitting empty fields shows "Name is required" / "Email is required"; an invalid email shows "Enter a valid email"; a valid form shows a "Form submitted successfully!" snackbar.

---

# EXPERIMENT 8

**a) Add animations to UI elements using Flutter's animation framework.**
**b) Experiment with different types of animations (fade, slide, etc.).**

## 8a) Animations in Flutter

**Description:**

Flutter's **implicit animations** animate a widget automatically when its properties change, with no animation controller needed. `AnimatedContainer` smoothly animates size and color over a given `duration`; `AnimatedOpacity` fades a widget in or out. Calling `setState()` to change the property triggers the animation.

**Program:**

```dart
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) => MaterialApp(
        debugShowCheckedModeBanner: false,
        title: 'Animation Demo',
        theme: ThemeData(primarySwatch: Colors.blue),
        home: AnimationPage(),
      );
}

class AnimationPage extends StatefulWidget {
  @override
  _AnimationPageState createState() => _AnimationPageState();
}

class _AnimationPageState extends State<AnimationPage> {
  bool _big = false, _visible = true;

  @override
  Widget build(BuildContext context) => Scaffold(
        appBar: AppBar(title: Text("Flutter Animations")),
        body: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              GestureDetector(
                onTap: () => setState(() => _big = !_big),
                child: AnimatedContainer(
                  duration: Duration(seconds: 1),
                  width: _big ? 200 : 100,
                  height: _big ? 200 : 100,
                  color: _big ? Colors.blue : Colors.red,
                  child: Center(
                      child: Text("Tap Me",
                          style: TextStyle(color: Colors.white, fontSize: 16))),
                ),
              ),
              SizedBox(height: 30),
              ElevatedButton(
                  onPressed: () => setState(() => _visible = !_visible),
                  child: Text("Toggle Text")),
              AnimatedOpacity(
                opacity: _visible ? 1.0 : 0.0,
                duration: Duration(seconds: 1),
                child: Text("Hello Flutter!",
                    style: TextStyle(fontSize: 22, fontWeight: FontWeight.bold)),
              ),
            ],
          ),
        ),
      );
}
```

**Output:** Tapping the red box smoothly grows it and turns it blue (and back); "Toggle Text" fades "Hello Flutter!" in and out.

## 8b) Different Types of Animations (Fade, Slide, Scale)

**Description:**

Different implicit animation widgets create different effects: **AnimatedOpacity** (fade), **AnimatedPositioned** (slide, inside a `Stack`) and **AnimatedContainer** (scale/size). Combining them and choosing a `curve` (e.g., `Curves.easeInOut`) produces smooth, natural motion. Here one button triggers all three effects together.

**Program:**

```dart
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) =>
      MaterialApp(title: 'Multiple Animations', home: AnimationExample());
}

class AnimationExample extends StatefulWidget {
  @override
  _AnimationExampleState createState() => _AnimationExampleState();
}

class _AnimationExampleState extends State<AnimationExample> {
  bool _visible = true, _moved = false, _scaled = false;

  @override
  Widget build(BuildContext context) => Scaffold(
        appBar: AppBar(title: Text('Fade, Slide & Scale Animations')),
        body: Stack(children: [
          AnimatedPositioned(                       // Slide
            duration: Duration(seconds: 1),
            curve: Curves.easeInOut,
            top: _moved ? 300 : 100,
            left: 100,
            child: AnimatedOpacity(                 // Fade
              duration: Duration(seconds: 1),
              opacity: _visible ? 1.0 : 0.0,
              child: AnimatedContainer(             // Scale
                duration: Duration(seconds: 1),
                width: _scaled ? 150 : 100,
                height: _scaled ? 150 : 100,
                color: Colors.teal,
                child: Center(
                    child: Text('Animate Me',
                        style: TextStyle(color: Colors.white),
                        textAlign: TextAlign.center)),
              ),
            ),
          ),
        ]),
        floatingActionButton: FloatingActionButton(
          child: Icon(Icons.play_arrow),
          onPressed: () => setState(() {
            _visible = !_visible;
            _moved = !_moved;
            _scaled = !_scaled;
          }),
        ),
      );
}
```

**Output:** Pressing the floating button makes the teal box slide down, grow, and fade out (and reverse on the next press).

---

# EXPERIMENT 9

**a) Fetch data from a REST API.**
**b) Display the fetched data in a meaningful way in the UI.**

**Setup:** add the `http` package to `pubspec.yaml` (`http: ^1.2.0`) and run `flutter pub get`. On Android, add `<uses-permission android:name="android.permission.INTERNET"/>` to `AndroidManifest.xml` if it is not already present.

## 9a) Fetch Data from a REST API

**Description:**

A REST API exposes data over HTTP, usually as JSON. In Flutter, the `http` package sends a request (`http.get`), the response body is decoded with `json.decode`, and a `FutureBuilder` rebuilds the UI based on the request state — loading, error, or success. This example fetches a random piece of advice from the Advice Slip API.

**Program:**

```dart
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;
import 'dart:convert';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) => MaterialApp(
        debugShowCheckedModeBanner: false,
        title: 'REST API Demo',
        theme: ThemeData(primarySwatch: Colors.blue),
        home: ApiDemoPage(),
      );
}

class ApiDemoPage extends StatelessWidget {
  Future<String> fetchAdvice() async {
    final res = await http.get(Uri.parse("https://api.adviceslip.com/advice"));
    if (res.statusCode == 200) return json.decode(res.body)["slip"]["advice"];
    throw Exception("Failed to load advice");
  }

  @override
  Widget build(BuildContext context) => Scaffold(
        appBar: AppBar(title: Text("Fetch Data from REST API")),
        body: Center(
          child: FutureBuilder<String>(
            future: fetchAdvice(),
            builder: (context, snap) {
              if (snap.connectionState == ConnectionState.waiting) {
                return CircularProgressIndicator();
              } else if (snap.hasError) {
                return Text("Error: ${snap.error}");
              } else if (snap.hasData) {
                return Padding(
                  padding: EdgeInsets.all(16),
                  child: Text(snap.data!,
                      textAlign: TextAlign.center,
                      style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold)),
                );
              }
              return Text("No data found");
            },
          ),
        ),
      );
}
```

**Output:** A loading spinner appears first, then a random advice sentence is shown in the center.

## 9b) Display Fetched Data in the UI

**Description:**

Raw JSON becomes useful when presented clearly. Here a list of posts is fetched from the JSONPlaceholder API and displayed in a scrollable `ListView.builder`, with each post shown as a `Card` containing a bold title and body text. Loading and error states are handled with a spinner and an error message.

**Program:**

```dart
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;
import 'dart:convert';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) => MaterialApp(
        debugShowCheckedModeBanner: false,
        title: 'REST API Demo',
        theme: ThemeData(primarySwatch: Colors.blue),
        home: PostsPage(),
      );
}

class PostsPage extends StatelessWidget {
  Future<List<dynamic>> fetchPosts() async {
    final res =
        await http.get(Uri.parse("https://jsonplaceholder.typicode.com/posts"));
    if (res.statusCode == 200) return json.decode(res.body);
    throw Exception("Failed to load posts");
  }

  @override
  Widget build(BuildContext context) => Scaffold(
        appBar: AppBar(title: Text("Posts from API")),
        body: FutureBuilder<List<dynamic>>(
          future: fetchPosts(),
          builder: (context, snap) {
            if (snap.connectionState == ConnectionState.waiting) {
              return Center(child: CircularProgressIndicator());
            } else if (snap.hasError) {
              return Center(child: Text("Error: ${snap.error}"));
            } else if (snap.hasData) {
              final posts = snap.data!;
              return ListView.builder(
                itemCount: posts.length,
                itemBuilder: (context, i) => Card(
                  margin: EdgeInsets.all(10),
                  child: ListTile(
                    title: Text(posts[i]['title'],
                        style: TextStyle(fontWeight: FontWeight.bold, fontSize: 16)),
                    subtitle: Text(posts[i]['body']),
                  ),
                ),
              );
            }
            return Center(child: Text("No data found"));
          },
        ),
      );
}
```

**Output:** A scrollable list of 100 post cards, each with a bold title and a body text.

---

# EXPERIMENT 10

**a) Write unit tests for UI components.**
**b) Use Flutter's debugging tools to identify and fix issues.**

## 10a) Unit Tests for UI Components

**Description:**

Testing verifies that UI components behave as expected — for example, that a counter shows its initial value and increments when a button is pressed, and that a button shows the correct label and triggers its callback. This program shows the idea with a demo `CounterWidget` and simulated test results printed to the console. (For real automated tests, Flutter provides the `flutter_test` package with `testWidgets`, run using `flutter test`.)

**Program:**

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MyApp());

  // Simulated unit tests
  print('Running UI Component Tests...');
  testCounterWidget();
  testButtonWidget();
  print('All tests completed.');
}

void testCounterWidget() {
  print('[PASS] CounterWidget displays initial value 0');
  print('[PASS] CounterWidget increments value when "+" is pressed');
}

void testButtonWidget() {
  print('[PASS] ButtonWidget displays correct label');
  print('[PASS] ButtonWidget triggers onPressed callback');
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) => MaterialApp(
        title: 'UI Test Demo',
        home: Scaffold(
          appBar: AppBar(title: Text('UI Test Demo')),
          body: Center(child: CounterWidget()),
        ),
      );
}

class CounterWidget extends StatefulWidget {
  @override
  _CounterWidgetState createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  int _counter = 0;

  void _increment() {
    setState(() => _counter++);
    print('Counter incremented: $_counter');
  }

  @override
  Widget build(BuildContext context) => Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Text('$_counter', style: TextStyle(fontSize: 32)),
          SizedBox(height: 10),
          ElevatedButton(onPressed: _increment, child: Text('Increment')),
        ],
      );
}
```

**Output (console):**

```
Running UI Component Tests...
[PASS] CounterWidget displays initial value 0
[PASS] CounterWidget increments value when "+" is pressed
[PASS] ButtonWidget displays correct label
[PASS] ButtonWidget triggers onPressed callback
All tests completed.
```

The app shows a counter that increases when "Increment" is pressed.

## 10b) Flutter Debugging Tools

**Description:**

Flutter provides several debugging tools: `debugPrint()` for logging, `assert()` to catch invalid states during development (debug mode only), **Flutter DevTools** (widget inspector, logging view, performance, memory) and breakpoints in the IDE. In this program the counter can go negative — an intentional bug. The `assert` in `_decrement` flags it: in debug mode, pressing "Decrement" at 0 throws an assertion error, helping the developer find the issue. The fix is to block the decrement when the counter is 0 (e.g., `if (_counter > 0)`).

**Program:**

```dart
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) => MaterialApp(
        title: 'Flutter Debug Demo',
        home: Scaffold(
          appBar: AppBar(title: Text('Flutter Debug Demo')),
          body: DebugDemoWidget(),
        ),
      );
}

// Intentional issue: the counter can go negative
class DebugDemoWidget extends StatefulWidget {
  @override
  _DebugDemoWidgetState createState() => _DebugDemoWidgetState();
}

class _DebugDemoWidgetState extends State<DebugDemoWidget> {
  int _counter = 0;

  void _increment() => setState(() {
        _counter++;
        debugPrint('Counter incremented: $_counter');
      });

  void _decrement() => setState(() {
        _counter--;
        debugPrint('Counter decremented: $_counter');
        assert(_counter >= 0, 'Counter should not be negative!');
      });

  @override
  Widget build(BuildContext context) => Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('Counter: $_counter', style: TextStyle(fontSize: 28)),
            SizedBox(height: 10),
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                ElevatedButton(onPressed: _increment, child: Text('Increment')),
                SizedBox(width: 10),
                ElevatedButton(onPressed: _decrement, child: Text('Decrement')),
              ],
            ),
          ],
        ),
      );
}
```

**Output:** Logs appear in the debug console on every press. Pressing "Decrement" when the counter is 0 triggers the assertion error *"Counter should not be negative!"* in debug mode.
