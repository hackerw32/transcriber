# FTW Transcriber - Full Version

Πλήρης έκδοση του FTW Transcriber χωρίς χρονικούς περιορισμούς!

## Χαρακτηριστικά

### Audio Playback
- Υποστήριξη πολλαπλών formats (MP3, WAV, OGG, FLAC, M4A)
- Play/Pause/Stop controls
- Έλεγχος ταχύτητας αναπαραγωγής (0.5x - 2.0x)
- Έλεγχος έντασης
- Skip forward/backward (5 δευτερόλεπτα)
- Progress bar με δυνατότητα αλλαγής θέσης

### Transcription
- Αυτόματη μεταγραφή με AI (Whisper)
- Automatic timestamp insertion
- Προσαρμοζόμενο timestamp format (MM:SS, HH:MM:SS, seconds)
- Χωρίς χρονικούς περιορισμούς - Full Version!

### Bookmarks
- Δημιουργία bookmarks σε συγκεκριμένες θέσεις
- Ονομασία bookmarks για εύκολη αναφορά

### Hotkeys
- F9: Play/Pause
- F10: Stop
- F11: Skip Backward 5s
- F12: Skip Forward 5s
- Ctrl+T: Add Timestamp

### Rewind on Resume (Σαν το original!)
- Όταν πατάτε pause και μετά play, το audio πηγαίνει αυτόματα πίσω
- Ρυθμίζεται από 0-10 δευτερόλεπτα (default: 4s)
- Βοηθάει να μην χάνετε τον συνειρμό κατά τη μεταγραφή
- Ρυθμίζεται από: Settings → Rewind on Resume

### UI Features
- Floating player window
- Σύγχρονο interface με χρώματα FTW Transcriber
- Dark theme για άνετη εργασία
- Real-time position tracking

## Εγκατάσταση

1. Εγκαταστήστε τα dependencies:
```bash
pip install -r requirements.txt
```

2. Για transcription με AI, το Whisper χρειάζεται FFmpeg:
   - Windows: Κατεβάστε από https://www.gyan.dev/ffmpeg/builds/
   - Προσθέστε το FFmpeg στο PATH

## Χρήση

Εκτελέστε το application:
```bash
python main.py
```

### Βασικά Βήματα:
1. Κάντε κλικ στο "Open Audio File" για να φορτώσετε ένα αρχείο
2. Χρησιμοποιήστε τα controls για αναπαραγωγή
3. Κάντε κλικ "Start Transcription" για αυτόματη μεταγραφή
4. Χρησιμοποιήστε "Add Timestamp" για χειροκίνητη προσθήκη timestamps
5. Χρησιμοποιήστε "Add Bookmark" για σημεία αναφοράς

## Διαφορές από το Original FTW Transcriber

✅ **ΧΩΡΙΣ περιορισμό 15 λεπτών** - Full version!
✅ Δωρεάν και open source
✅ Cross-platform (Windows, macOS, Linux)
✅ AI-powered transcription με Whisper
✅ Σύγχρονο UI

## Τεχνικές Λεπτομέρειες

- **GUI**: Tkinter
- **Audio Playback**: Pygame
- **Transcription**: OpenAI Whisper
- **Hotkeys**: Pynput
- **Language**: Python 3.8+

## Σημειώσεις

- Η πρώτη φορά που θα κάνετε transcription, το Whisper θα κατεβάσει το model (~140MB)
- Το transcription μπορεί να πάρει χρόνο ανάλογα με το μήκος του audio
- Για καλύτερα αποτελέσματα transcription, χρησιμοποιήστε καθαρό audio

## License

Free to use - No restrictions!
