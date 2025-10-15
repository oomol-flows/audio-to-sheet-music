# Audio to Sheet Music Converter

## What is This?

The **Audio to Sheet Music Converter** is a visual workflow tool that transforms your audio recordings into readable sheet music. Whether you're a musician wanting to transcribe a melody, a music teacher creating educational materials, or a composer documenting your ideas, this tool makes it easy to convert audio files into professional music notation.

## What Can It Do?

This workflow automatically:

1. **Converts Audio to MIDI** - Analyzes your audio file and extracts the musical notes
2. **Generates Sheet Music** - Transforms the MIDI data into professional sheet music in your preferred format

No coding required - just connect the blocks and configure your preferences!

## Available Blocks

### Audio to MIDI Block
**Purpose:** Converts audio files (like MP3, WAV) into MIDI format by detecting musical notes.

**What You Can Adjust:**
- **Audio File** - Select the audio file you want to convert
- **Onset Threshold** (0-1) - Controls how sensitive the converter is to note beginnings (default: 0.5)
- **Frame Threshold** (0-1) - Fine-tunes note detection accuracy (default: 0.3)
- **Minimum Note Length** - Ignores very short notes (default: 0.127 seconds)
- **Minimum Frequency** - Filters out low-frequency sounds (optional)
- **Maximum Frequency** - Filters out high-frequency sounds (optional)

**What It Produces:**
- A MIDI file containing the detected musical notes

### MIDI to Sheet Music Block
**Purpose:** Converts MIDI files into readable sheet music notation.

**What You Can Adjust:**
- **MIDI File** - The MIDI file to convert (usually connected from the Audio to MIDI block)
- **Output Format** - Choose from:
  - **PNG** - Image format, great for web and presentations
  - **PDF** - Print-ready format, ideal for physical sheet music
  - **MusicXML** - Universal format that works with most music software
  - **LilyPond** - Advanced format for professional music engraving
- **Output Path** - Where to save the generated sheet music

**What It Produces:**
- Sheet music file in your chosen format, ready to view, print, or edit

## Common Use Cases

### For Musicians
- **Transcribe Performances** - Record yourself playing and get instant sheet music
- **Document Musical Ideas** - Quickly capture melodies hummed or played on an instrument
- **Learn Songs** - Convert recordings into sheet music to study and practice

### For Music Teachers
- **Create Teaching Materials** - Generate sheet music from audio examples
- **Analyze Student Recordings** - Convert student performances into notation for feedback
- **Prepare Lesson Plans** - Transform audio resources into printable scores

### For Composers
- **Archive Compositions** - Convert audio sketches into formal notation
- **Share Work** - Provide both audio and sheet music versions of compositions
- **Experiment Freely** - Try ideas on an instrument, then convert to notation later

## How to Use

### Basic Workflow
1. **Prepare Your Audio** - Have your audio file ready (MP3, WAV, etc.)
2. **Open the Workflow** - Load the Audio to Sheet Music workflow in OOMOL
3. **Connect Your Audio** - Select your audio file in the Audio to MIDI block
4. **Adjust Settings** - Fine-tune the conversion parameters if needed
5. **Choose Output Format** - Select PDF, PNG, MusicXML, or LilyPond
6. **Set Output Location** - Specify where to save the sheet music
7. **Run the Workflow** - Execute and wait for your sheet music to be generated

### Tips for Best Results

**Audio Quality Matters:**
- Use clear recordings with minimal background noise
- Single instrument recordings work best
- Avoid recordings with multiple instruments playing simultaneously

**Adjusting Detection:**
- If notes are missed, try lowering the onset threshold
- If too many false notes appear, try raising the thresholds
- Use frequency filters to focus on specific pitch ranges

**Choosing Output Format:**
- Use **PDF** for printing or archiving
- Use **PNG** for quick previews or web sharing
- Use **MusicXML** if you plan to edit in notation software like MuseScore or Finale
- Use **LilyPond** for professional publication-quality output

## Getting Started

### Prerequisites
This is an OOMOL workflow package. You'll need:
- OOMOL Platform installed
- Both dependency packages installed:
  - `audio-to-midi` (v0.0.1)
  - `midi-to-sheet-music` (v0.0.1)

### Installation
1. Clone or download this workflow package
2. Open it in OOMOL Platform
3. The dependencies will be automatically installed on first run

### First Run
1. Navigate to the `subflows` directory
2. Open the main workflow
3. Try the example audio file to see how it works
4. Replace with your own audio and adjust settings as needed

## Technical Details

**Supported Audio Formats:**
- MP3, WAV, FLAC, and other common audio formats

**Output Formats:**
- PNG (image)
- PDF (document)
- MusicXML (interchange format)
- LilyPond (professional engraving)

**Processing:**
- Python-based audio analysis
- Automatic note detection and MIDI conversion
- Professional music notation rendering

## Support and Feedback

If you encounter any issues or have suggestions:
- Check the OOMOL documentation
- Review the workflow configuration
- Ensure audio files are clear and properly formatted

## Version

Current version: 0.0.1

## License

This project follows the OOMOL package licensing guidelines.

---

**Note:** This is a visual workflow tool - no programming knowledge required! Simply connect the blocks, configure your preferences, and let the workflow do the work.