# Flash Card App 🎴

A simple and interactive flashcard application built with Python and Tkinter to help you learn French vocabulary.

## Features ✨

- **Interactive Learning**: Flashcards automatically flip after 3 seconds to reveal translations
- **Progress Tracking**: Words you know are removed and saved separately
- **Persistent Data**: Your learning progress is saved between sessions
- **Clean UI**: Simple, distraction-free interface with custom card images

## How It Works 🔄

1. A random French word is displayed on the front of the card
2. After 3 seconds, the card automatically flips to show the English translation
3. Click the ✓ button if you knew the word (removes it from your learning list)
4. Click the ✗ button to see the next word (keeps it in your learning list)

## Installation 📦

### Prerequisites
- Python 3.x
- pandas library

### Setup
1. Clone or download this repository
2. Install required dependencies:
   ```bash
   pip install pandas
   ```

## File Structure 📁

```
flash-card-project/
├── main.py
├── data/
│   ├── french_words.csv (original word list)
│   └── words_to_learn.csv (auto-generated)
├── images/
│   ├── card_front.png
│   ├── card_back.png
│   ├── right.png
│   └── wrong.png
└── README.md
```

## Usage 🚀

1. Run the application:
   ```bash
   python main.py
   ```

2. The app will:
   - Load your progress from `words_to_learn.csv` (if it exists)
   - Otherwise, start fresh with `french_words.csv`

3. Interact with the cards:
   - Wait for the card to flip (3 seconds)
   - Click ✓ if you knew the word
   - Click ✗ to move to the next word

## Data Files 📊

### french_words.csv
Contains the original list of French-English word pairs:
```csv
French,English
partir,to leave
arriver,to arrive
...
```

### words_to_learn.csv
Automatically created and updated with words you haven't mastered yet. This file persists your learning progress between sessions.

## Customization 🎨

You can customize the app by:
- Replacing card images in the `images/` folder
- Changing the background color (modify `BACKGROUND_COLOR` variable)
- Adding your own word lists (edit `french_words.csv`)
- Adjusting flip timing (change `3000` milliseconds in `next_card()` function)

## Technical Details 🔧

- **Language**: Python 3
- **GUI Framework**: Tkinter
- **Data Handling**: pandas
- **Card Flip Timer**: 3 seconds (3000ms)
- **Image Format**: PNG

## Known Issues ⚠️

- Only supports PNG images for cards and buttons
- CSV files must have "French" and "English" column headers
- Window size is fixed (not responsive)

## Future Improvements 💡

- [ ] Add support for multiple languages
- [ ] Include pronunciation audio
- [ ] Add statistics and progress tracking
- [ ] Implement spaced repetition algorithm
- [ ] Make window responsive/resizable
- [ ] Add dark mode

## License 📄

This project is open source and available for educational purposes.

## Contributing 🤝

Feel free to fork this project and submit pull requests for any improvements!

---

**Happy Learning! 📚✨**
