# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Repository Overview

**apistorage** (also known as bxmlstorage) is a static file storage repository for Bandwidth API sample applications. It contains:

1. **BXML (Bandwidth XML) files** - XML documents that control programmable voice calls through Bandwidth's Voice API
2. **Sample media files** - Audio files (WAV) and various media formats for MMS testing

This repository serves as a centralized location for sample applications to reference test files via URL.

## Directory Structure

```
/
├── README.md                    # Brief repository description
├── CLAUDE.md                    # AI assistant guidelines (this file)
├── *.wav                        # Audio files for voice applications (1.wav - 10.wav)
├── *.xml                        # BXML response files for voice calls
├── test.ics                     # Sample iCalendar file
└── mms_samples/                 # Sample media files for MMS messaging
    ├── sample.gif               # Animated image
    ├── sample.ics               # Calendar invite
    ├── sample.jpg               # JPEG image
    ├── sample.mov               # QuickTime video
    ├── sample.mp3               # MP3 audio
    ├── sample.mp4               # MP4 video
    ├── sample.mpg               # MPEG video
    ├── sample.pdf               # PDF document
    ├── sample.png               # PNG image
    ├── sample.tiff              # TIFF image
    ├── sample.vcf               # vCard contact file
    ├── sample.wav               # WAV audio
    ├── sample.webm              # WebM video
    └── sample.wmv               # Windows Media video
```

## BXML File Reference

### Purpose
BXML files define Voice API responses that instruct Bandwidth how to handle voice calls.

### Current Files

| File | Description |
|------|-------------|
| `sample_voice.xml` | Basic voice transfer to Bandwidth executive with spoken prompt |
| `sample_multiresponse.xml` | Multi-party transfer with multiple phone number options |
| `slingtest1.xml` | Simple SpeakSentence greeting using Sophia voice |
| `transfer_with_from.xml` | Call transfer with private caller ID |

### Common BXML Elements Used
- `<Response>` - Root element for all BXML documents
- `<SpeakSentence>` - Text-to-speech with voice, gender, and locale attributes
- `<Transfer>` - Call transfer with destination number and optional caller ID
- `<PhoneNumber>` - Nested in Transfer for multi-party calls

## Key Conventions

### File Naming
- WAV audio files use simple numeric naming (1.wav - 10.wav)
- XML files use descriptive snake_case naming
- Sample media files in `mms_samples/` use `sample.{extension}` format

### BXML Format
- Use XML declaration: `<?xml version="1.0" encoding="UTF-8"?>`
- Root element is always `<Response>`
- Use proper indentation (4 spaces)
- Phone numbers use E.164 format (+1XXXXXXXXXX)

### Voice Attributes
- `voice`: Named voice (e.g., "paul", "Sophia")
- `gender`: "male" or "female"
- `locale`: Language/region code (e.g., "en_US")

## Development Workflow

### Adding New Files
1. Place BXML files in the root directory
2. Place media samples in `mms_samples/` directory
3. Use descriptive filenames that indicate purpose
4. Commit with clear message describing the file's purpose

### Modifying BXML
1. Validate XML syntax before committing
2. Use real phone numbers only for test accounts
3. Test BXML responses with Bandwidth Voice API

### No Build Process
This is a static file repository with no build, test, or lint processes.

## Important Notes

- **Phone Numbers**: BXML files may contain test phone numbers - do not use for unauthorized calling
- **Media Files**: Sample files are for testing Bandwidth MMS capabilities
- **URL References**: Files in this repo are typically referenced via raw GitHub URLs in sample applications
- **No Secrets**: This repository contains no credentials or API keys (and should never contain any)

## Common Tasks for AI Assistants

### Creating New BXML Files
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
    <SpeakSentence voice="Sophia">
        Your message here
    </SpeakSentence>
</Response>
```

### Adding Transfer Functionality
```xml
<Transfer transferTo="+1XXXXXXXXXX">
    <SpeakSentence voice="paul">Connecting your call</SpeakSentence>
</Transfer>
```

### Referencing Files
Files should be referenced using the raw GitHub content URL format when used in external applications.
