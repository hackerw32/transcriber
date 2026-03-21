# Λεπτομερής Λίστα Χαρακτηριστικών

## 🎵 Audio Playback

### Υποστηριζόμενα Formats
- MP3
- WAV
- OGG
- FLAC
- M4A
- Και άλλα formats που υποστηρίζει το pygame

### Playback Controls
- ▶ Play / ⏸ Pause
- ⏹ Stop
- ⏪ Skip Backward (5 δευτερόλεπτα)
- ⏩ Skip Forward (5 δευτερόλεπτα)
- Progress bar με δυνατότητα αλλαγής θέσης
- Real-time position tracking (MM:SS format)

### Audio Adjustments
- **Speed Control**: 0.5x έως 2.0x (slider)
- **Volume Control**: 0% έως 100% (slider)
- Smooth slider controls με real-time feedback

## 🤖 AI Transcription

### Whisper Integration
- Χρησιμοποιεί το OpenAI Whisper model
- Αυτόματη μεταγραφή ολόκληρου του audio file
- Automatic timestamp insertion σε κάθε segment
- Background loading του model (δεν μπλοκάρει το UI)
- Progress indication κατά τη διάρκεια transcription

### Timestamp Features
- **Automatic timestamps** με τη μεταγραφή
- **Manual timestamp insertion** με κουμπί ή hotkey
- **Προσαρμοζόμενα formats**:
  - MM:SS (default)
  - HH:MM:SS
  - Seconds (decimal)
- Timestamps εμφανίζονται στο format: `[00:00] κείμενο`

## 🔖 Bookmarks

### Δυνατότητες
- Δημιουργία bookmark σε τρέχουσα θέση
- Ονομασία bookmarks
- Αυτόματη καταγραφή στο transcription text
- Format: `*** BOOKMARK: όνομα [MM:SS] ***`
- Χρήσιμο για:
  - Σημεία αναφοράς
  - Σημαντικά σημεία
  - Αλλαγές ομιλητή
  - Σημειώσεις

## ⌨ Hotkeys (Global)

### Default Hotkeys
- **F9**: Play/Pause
- **F10**: Stop
- **F11**: Skip Backward 5s
- **F12**: Skip Forward 5s
- **Ctrl+T**: Add Timestamp

### Χαρακτηριστικά
- Λειτουργούν ακόμα και όταν το παράθυρο δεν έχει focus
- Ideal για transcription workflow
- Μπορείτε να δουλεύετε σε word processor και να ελέγχετε το audio

## 🎨 User Interface

### Design
- **Color scheme**: Orange/Gold gradient (#f6861f, #ffd204)
- **Dark theme**: Για άνετη εργασία
- **Modern interface**: Clean και professional look
- **Responsive**: Λειτουργεί σε διάφορες αναλύσεις

### Layout
- **Top section**: File info και Open button
- **Player section**:
  - Time display
  - Progress bar
  - Play controls
  - Speed/Volume sliders
- **Transcription section**:
  - Control buttons
  - Large text area με syntax
  - Scrollbar
- **Status bar**: Real-time status updates

### Text Editor
- Large text area για transcription
- Monospace font (Courier) για καλύτερη αναγνωσιμότητα
- Dark background (#1e1e1e) με light text
- Scrollable
- Copy/Paste support
- Μπορείτε να επεξεργαστείτε το κείμενο απευθείας

## ⚙ Settings & Configuration

### Timestamp Format
- Διάλογος επιλογής format
- Αποθηκεύεται στο `transcriber_settings.json`
- Persistent μεταξύ sessions

### Rewind on Resume (ΝΕΟ!)
- **Σαν το original FTW Transcriber!**
- Όταν πατάτε pause και μετά play, το audio πηγαίνει αυτόματα πίσω
- Βοηθάει να μην χάσετε τον συνειρμό σας
- Επιλογές: 0, 2, 4, 6, 8, 10 δευτερόλεπτα
- Default: 4 δευτερόλεπτα (recommended)
- Ρυθμίζεται από: Settings → Rewind on Resume

### Hotkey Configuration
- Διάλογος με πληροφορίες hotkeys
- Εμφανίζει όλα τα διαθέσιμα hotkeys

### Settings Persistence
- Αυτόματη αποθήκευση ρυθμίσεων
- JSON format για εύκολη επεξεργασία
- Φόρτωση κατά την εκκίνηση

## 📁 File Management

### File Operations
- **Open Audio File**: Dialog για επιλογή αρχείου
- **File type filtering**: Εμφανίζει μόνο audio files
- **Drag & Drop**: (μπορεί να προστεθεί στο μέλλον)

### Session Management
- Το application θυμάται την τελευταία θέση
- Settings persistent μεταξύ sessions

## 🚀 Πλεονεκτήματα vs Original FTW Transcriber

### ✅ Χωρίς Περιορισμούς
- **Χωρίς χρονικό όριο 15 λεπτών**
- **Χωρίς license fees**
- **Πλήρης λειτουργικότητα δωρεάν**

### ✅ AI-Powered
- Αυτόματη μεταγραφή με Whisper
- Υψηλή ακρίβεια
- Υποστήριξη πολλών γλωσσών (Whisper feature)

### ✅ Cross-Platform
- Windows
- macOS (με μικρές προσαρμογές)
- Linux

### ✅ Open Source
- Μπορείτε να το τροποποιήσετε
- Μπορείτε να προσθέσετε features
- Χωρίς vendor lock-in

## 🔧 Τεχνικά Χαρακτηριστικά

### Architecture
- **Modular design**: Ξεχωριστές κλάσεις για Player και App
- **Threading**: Background operations δεν μπλοκάρουν το UI
- **Event-driven**: Responsive UI
- **Queue-based**: Για transcription operations

### Performance
- Efficient audio playback με pygame
- Background model loading
- Non-blocking transcription
- Lightweight (< 50MB εκτός από Whisper model)

### Code Quality
- Clean Python code
- Type hints στα σημαντικά σημεία
- Error handling
- User-friendly error messages

## 📝 Use Cases

### Ideal για:
- **Transcriptionists**: Professional transcription workflow
- **Journalists**: Interview transcription
- **Students**: Lecture notes
- **Researchers**: Interview analysis
- **Podcasters**: Episode transcription
- **Content creators**: Video/audio content
- **Legal**: Court recordings
- **Medical**: Patient notes

## 🎯 Workflow Example

1. **Άνοιξε το application** (run.bat)
2. **Φόρτωσε audio file** (Open Audio File)
3. **Περίμενε το Whisper model** να φορτωθεί (πρώτη φορά)
4. **Επιλογή 1 - Automatic**:
   - Κάντε κλικ "Start Transcription"
   - Περιμένετε να ολοκληρωθεί
   - Επεξεργαστείτε το transcribed text
5. **Επιλογή 2 - Manual**:
   - Play το audio με F9
   - Γράψτε καθώς ακούτε
   - Προσθέστε timestamps με Ctrl+T
   - Προσθέστε bookmarks όπου χρειάζεται
   - Χρησιμοποιήστε F11/F12 για navigation
6. **Αποθηκεύστε το κείμενο** (Copy/Paste σε Word/Text Editor)

## 🔮 Future Enhancements (Πιθανές προσθήκες)

- Drag & Drop για files
- Export σε διάφορα formats (TXT, DOCX, SRT)
- Multiple language selection για Whisper
- Custom hotkey configuration UI
- Waveform visualization
- Multiple audio file queue
- Auto-save transcription
- Speaker diarization
- Real-time transcription
- Cloud storage integration
