
![Chewy GIF](https://github.com/user-attachments/assets/2469458b-6977-4148-93d9-cdcbcf6f9a4a)

import 'package:flutter/material.dart';

void main() => runApp(ChewyApp());

class ChewyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Chewy Word Pop',
      home: Scaffold(
        appBar: AppBar(title: Text('Chewy Word Pop')),
        body: Center(child: Text('Welcome to Chewy’s game!')),
      ),
    );
  }
}




import 'package:flutter/material.dart';

class PuzzleScreen extends StatelessWidget {
  final List<List<String>> puzzleGrid = [
    ['E','C','L','Z','D','S','M','F','H','J'],
    ['L','H','O','X','T','M','O','I','V','A'],
    ['E','L','G','N','I','A','J','W','L','C'],
    ['N','O','A','X','O','T','I','J','Y','K'],
    ['A','E','N','D','P','T','G','G','F','S'],
    ['S','O','F','I','A','H','R','U','O','O'],
    ['H','E','N','R','Y','E','A','H','F','N'],
    ['N','M','X','A','G','W','C','W','P','Q'],
    ['I','M','M','V','R','U','E','K','W','D'],
    ['R','A','N','A','H','F','U','E','X','J'],
  ];

  final List<Color> tileColors = [
    Colors.pink.shade200, Colors.yellow.shade200,
    Colors.blue.shade200, Colors.green.shade200,
    Colors.purple.shade200, Colors.orange.shade200
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Chewy's Word Pop")),
      body: Center(
        child: GridView.builder(
          padding: EdgeInsets.all(12),
          gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
            crossAxisCount: 10,
            crossAxisSpacing: 4,
            mainAxisSpacing: 4,
          ),
          itemCount: 100,
          itemBuilder: (context, index) {
            final row = index ~/ 10;
            final col = index % 10;
            return Container(
              decoration: BoxDecoration(
                color: tileColors[(row + col) % tileColors.length],
                borderRadius: BorderRadius.circular(12),
              ),
              child: Center(
                child: Text(
                  puzzleGrid[row][col],
                  style: TextStyle(
                    fontSize: 24,
                    fontWeight: FontWeight.bold,
                    color: Colors.white
                  ),
                ),
              ),
            );
          },
        ),
      ),
    );
  }
}



Column(
  mainAxisSize: MainAxisSize.min,
  children: [
    ElevatedButton(
      onPressed: () {
        // logic to check word and give cheer
      },
      child: Text("I Found It!"),
    ),
    SizedBox(height: 10),
    ElevatedButton(
      onPressed: () {
        // move to next puzzle
      },
      child: Text("Next Puzzle"),
    ),
  ],
),



assets/chewy.gif

flutter:
  assets:
    - assets/chewy.gif


flutter:
  assets:
    - assets/chewy.gif

import 'package:flutter/material.dart';
import 'dart:math';

class ChewyPuzzlePage extends StatefulWidget {
  const ChewyPuzzlePage({Key? key}) : super(key: key);

  @override
  State<ChewyPuzzlePage> createState() => _ChewyPuzzlePageState();
}

class _ChewyPuzzlePageState extends State<ChewyPuzzlePage> {
  final Map<String, List<String>> categories = {
    "Names": ["Mason", "Nathan", "Nate", "Aiden", "Shane", "Leo", "Elena", "Sofia", "Sage", "Serenity", "Aaliyah", "Isabella", "Liam", "Emma", "Noah", "Olivia", "James", "Ava", "Lucas", "Mia"],
    "Sports": ["Soccer", "Baseball", "Tennis", "Football", "Basketball", "Golf", "Hockey", "Swimming", "Running", "Cycling"],
    "Colors": ["Red", "Blue", "Green", "Yellow", "Purple", "Orange", "Pink", "Brown", "Black", "White"],
    "Rainbow": ["Rainbow", "Colorful", "Shine", "Sky", "Sunlight", "Magic", "Bright", "Glow", "Sparkle", "Twinkle"],
    "Animals": ["Cat", "Dog", "Elephant", "Giraffe", "Lion", "Tiger", "Monkey", "Zebra", "Horse", "Bear"],
    "Fruits": ["Apple", "Banana", "Cherry", "Grape", "Orange", "Peach", "Pear", "Pineapple", "Strawberry", "Watermelon"],
    "Princesses": ["Crown", "Castle", "Tiara", "Dress", "Magic", "Ball", "Royal", "Queen", "Prince", "Princess"],
    "Foods": ["Pizza", "Burger", "Taco", "Salad", "Sushi", "Fries", "Cake", "Soup", "Pasta", "Steak"],
    "Vegetables": ["Carrot", "Potato", "Tomato", "Lettuce", "Broccoli", "Spinach", "Onion", "Pepper", "Corn", "Peas"],
  };

  List<List<String>> puzzleGrid = [];
  final int gridSize = 10;
  String currentCategory = "Names";
  final List<Color> tileColors = [
    Colors.pink.shade200,
    Colors.yellow.shade200,
    Colors.blue.shade200,
    Colors.green.shade200,
    Colors.purple.shade200,
    Colors.orange.shade200,
  ];

  @override
  void initState() {
    super.initState();
    generatePuzzle();
  }

  void generatePuzzle() {
    final words = List<String>.from(categories[currentCategory]!);
    words.shuffle();
    final selectedWords = words.take(10).map((w) => w.toUpperCase()).toList();

    List<List<String>> grid = List.generate(gridSize, (_) => List.generate(gridSize, (_) => '', growable: false), growable: false);
    final random = Random();

    for (String word in selectedWords) {
      bool placed = false;
      int attempts = 0;
      while (!placed && attempts < 100) {
        int row = random.nextInt(gridSize);
        int col = random.nextInt(gridSize - word.length);
        bool fits = true;
        for (int i = 0; i < word.length; i++) {
          if (grid[row][col + i] != '' && grid[row][col + i] != word[i]) {
            fits = false;
            break;
          }
        }
        if (fits) {
          for (int i = 0; i < word.length; i++) {

import 'package:flutter/material.dart';
import 'dart:math';

class ChewyPuzzlePage extends StatefulWidget {
  const ChewyPuzzlePage({Key? key}) : super(key: key);

  @override
  State<ChewyPuzzlePage> createState() => _ChewyPuzzlePageState();
}

class _ChewyPuzzlePageState extends State<ChewyPuzzlePage> {
  final Map<String, List<String>> categories = {
    "Names": ["Mason", "Nathan", "Nate", "Aiden", "Shane", "Leo", "Elena", "Sofia", "Sage", "Serenity", "Aaliyah", "Isabella", "Liam", "Emma", "Noah", "Olivia", "James", "Ava", "Lucas", "Mia"],
    "Sports": ["Soccer", "Baseball", "Tennis", "Football", "Basketball", "Golf", "Hockey", "Swimming", "Running", "Cycling"],
    "Colors": ["Red", "Blue", "Green", "Yellow", "Purple", "Orange", "Pink", "Brown", "Black", "White"],
    "Rainbow": ["Rainbow", "Colorful", "Shine", "Sky", "Sunlight", "Magic", "Bright", "Glow", "Sparkle", "Twinkle"],
    "Animals": ["Cat", "Dog", "Elephant", "Giraffe", "Lion", "Tiger", "Monkey", "Zebra", "Horse", "Bear"],
    "Fruits": ["Apple", "Banana", "Cherry", "Grape", "Orange", "Peach", "Pear", "Pineapple", "Strawberry", "Watermelon"],
    "Princesses": ["Crown", "Castle", "Tiara", "Dress", "Magic", "Ball", "Royal", "Queen", "Prince", "Princess"],
    "Foods": ["Pizza", "Burger", "Taco", "Salad", "Sushi", "Fries", "Cake", "Soup", "Pasta", "Steak"],
    "Vegetables": ["Carrot", "Potato", "Tomato", "Lettuce", "Broccoli", "Spinach", "Onion", "Pepper", "Corn", "Peas"],
  };

  List<List<String>> puzzleGrid = [];
  final int gridSize = 10;
  String currentCategory = "Names";
  final List<Color> tileColors = [
    Colors.pink.shade200,
    Colors.yellow.shade200,
    Colors.blue.shade200,
    Colors.green.shade200,
    Colors.purple.shade200,
    Colors.orange.shade200,
  ];

  @override
  void initState() {
    super.initState();
    generatePuzzle();
  }

  void generatePuzzle() {
    final words = List<String>.from(categories[currentCategory]!);
    words.shuffle();
    final selectedWords = words.take(10).map((w) => w.toUpperCase()).toList();

    List<List<String>> grid = List.generate(gridSize, (_) => List.generate(gridSize, (_) => '', growable: false), growable: false);
    final random = Random();

    for (String word in selectedWords) {
      bool placed = false;
      int attempts = 0;
      while (!placed && attempts < 100) {
        int row = random.nextInt(gridSize);
        int col = random.nextInt(gridSize - word.length);
        bool fits = true;
        for (int i = 0; i < word.length; i++) {
          if (grid[row][col + i] != '' && grid[row][col + i] != word[i]) {
            fits = false;
            break;
          }
        }
        if (fits) {
          for (int i = 0; i < word.length; i++) {
            grid[row][col + i] = word[i];
          }
          placed = true;
        }
        attempts++;
      }
    }

    // Fill the rest with random letters
    for (int r = 0; r < gridSize; r++) {
      for (int c = 0; c < gridSize; c++) {
        if (grid[r][c] == '') {
          grid[r][c] = String.fromCharCode(65 + random.nextInt(26));
        }
      }
    }

    setState(() {
      puzzleGrid = grid;
    });
  }

  void nextCategoryPuzzle() {
    final keys = categories.keys.toList();
    final nextIndex = (keys.indexOf(currentCategory) + 1) % keys.length;
    setState(() {
      currentCategory = keys[nextIndex];
    });
    generatePuzzle();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.lightBlue.shade100,
      appBar: AppBar(
        title: Text("Chewy’s Word Pop - $currentCategory"),
        backgroundColor: Colors.deepPurple.shade300,
      ),
      body: Column(
        children: [
          SizedBox(height: 10),
          Image.asset('assets/chewy.gif', height: 120),
          SizedBox(height: 10),
          Expanded(
            child: GridView.builder(
              padding: const EdgeInsets.all(10),
              gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
                crossAxisCount: gridSize,
                crossAxisSpacing: 5,
                mainAxisSpacing: 5,
              ),
              itemCount: gridSize * gridSize,
              itemBuilder: (context, index) {
                int row = index ~/ gridSize;
                int col = index % gridSize;
                String letter = puzzleGrid[row][col];
                Color color = tileColors[(row + col) % tileColors.length];
                return Container(
                  decoration: BoxDecoration(
                    color: color,
                    borderRadius: BorderRadius.circular(10),
                  ),
                  child: Center(
                    child: Text(
                      letter,
                      style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold, color: Colors.white),
                    ),
                  ),
                );
              },
            ),
          ),
          Row(
            mainAxisAlignment: MainAxisAlignment.spaceEvenly,
            children: [
              ElevatedButton(
                onPressed: () {
                  ScaffoldMessenger.of(context).showSnackBar(
                    SnackBar(content: Text("Paw-some! Keep going!")),
                  );
                },
                style: ElevatedButton.styleFrom(backgroundColor: Colors.green),
                child: Text("I Found It!"),
              ),
              ElevatedButton(
                onPressed: nextCategoryPuzzle,
                style: ElevatedButton.styleFrom(backgroundColor: Colors.orange),
                child: Text("Next Puzzle"),
              ),
            ],
          ),
          SizedBox(height: 20),
        ],
      ),
    );
  }
}


/assets/chewy.gif

flutter:
  assets:
    - assets/chewy.gif

void main() {
  runApp(MaterialApp(
    home: ChewyPuzzlePage(),
    debugShowCheckedModeBanner: false,
  ));


chewys_word_pop/
├── lib/
│   ├── main.dart               # Launches the app
│   ├── home_screen.dart        # Category button screen
│   └── puzzle_screen.dart      # Colorful puzzle grid
├── assets/
│   ├── chewy.gif               # Chewy character
│   └── cheer.mp3               # Sound for “Great Job”
├── pubspec.yaml                # Dependencies + assets


