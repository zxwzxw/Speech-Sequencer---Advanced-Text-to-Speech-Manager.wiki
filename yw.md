# Speech Sequencer Plugin Documentation

## Table of Contents
- [[Overview](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#overview)](#overview)
- [[Installation](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#installation)](#installation)
- [[Core Components](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#core-components)](#core-components)
- [[Getting Started](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#getting-started)](#getting-started)
- [[C++ Usage](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#c-usage)](#c-usage)
- [[Blueprint Usage](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#blueprint-usage)](#blueprint-usage)
- [[Advanced Features](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#advanced-features)](#advanced-features)
- [[Best Practices](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#best-practices)](#best-practices)
- [[FAQ](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#faq)](#faq)

## Overview

Speech Sequencer is a powerful text-to-speech management plugin for Unreal Engine 5 that handles intelligent text processing, sentence segmentation, and audio playback sequencing. It's designed to work seamlessly with any TTS solution.

### Key Features
- Intelligent text segmentation for both English and Chinese
- Real-time streaming text support
- Comprehensive playback control
- Event-driven architecture
- Blueprint-friendly API

## Installation

1. Copy the `SpeechSequencer` folder to your project's `Plugins` directory
2. Regenerate project files
3. Enable the plugin in your project settings
4. Add the module dependency to your project's `.Build.cs` file:

```csharp
PublicDependencyModuleNames.AddRange(new string[] { 
    "Core", 
    "CoreUObject", 
    "Engine", 
    "SpeechSequencer" 
});
```

## Core Components

### ASpeechSequencerManager
The main actor class that manages the entire speech sequencing system.

### FSpeechSentence
Structure representing a single sentence with metadata:
- `Text` - The sentence text
- `Duration` - Audio duration
- `bProcessed` - Processing status
- `AudioPath` - Path to audio file
- `SourceKey` - Source identifier

### FTextProcessingRules
Configuration structure for text processing:
- `MinSentenceLength` - Minimum sentence length (default: 3)
- `MaxSentenceLength` - Maximum sentence length (default: 150)
- `bKeepPunctuation` - Keep punctuation marks (default: true)
- `bMergeShortSentences` - Merge short sentences (default: true)
- `ShortSentenceThreshold` - Threshold for short sentences (default: 10)
- `bSplitLongSentencesAtComma` - Split long sentences at commas (default: true)
- `LongSentenceThreshold` - Threshold for long sentences (default: 100)

## Getting Started

### Basic Setup (Blueprint)

1. **Create the Manager**
   - Add `SpeechSequencerManager` actor to your level
   - Or spawn it dynamically in Blueprint

2. **Configure Settings**
   ```
   Set Delay Between Sentences: 0.3
   Set Max Wait Time For Audio: 30.0
   Set Auto Skip On Audio Timeout: true
   ```

3. **Bind Events**
   - `OnSentenceStartAdvanced` - Fired when a sentence starts
   - `OnSentenceAudioRequestAdvanced` - Fired when audio is needed
   - `OnSentenceCompleteAdvanced` - Fired when a sentence completes
   - `OnAllSentencesComplete` - Fired when all sentences are done

### Basic Setup (C++)

```cpp
// In your actor or game mode
UPROPERTY()
ASpeechSequencerManager* SpeechManager;

void AMyActor::BeginPlay()
{
    Super::BeginPlay();
    
    // Spawn the manager
    SpeechManager = GetWorld()->SpawnActor<ASpeechSequencerManager>();
    
    // Bind events
    SpeechManager->OnSentenceAudioRequestAdvanced.AddDynamic(
        this, &AMyActor::HandleAudioRequest);
    SpeechManager->OnAllSentencesComplete.AddDynamic(
        this, &AMyActor::HandleSequenceComplete);
}
```

## C++ Usage

### Starting a Text Sequence

```cpp
// Method 1: Using text map
TMap<FString, FString> TextMap;
TextMap.Add("[1]", "Hello, this is the first sentence.");
TextMap.Add("[2]", "This is the second sentence!");

FTextProcessingRules Rules;
Rules.MinSentenceLength = 5;
Rules.bMergeShortSentences = true;

SpeechManager->StartTextSequence(TextMap, Rules);

// Method 2: Using sentence array
TArray<FSpeechSentence> Sentences;
FSpeechSentence Sentence1;
Sentence1.Text = "This is a test sentence.";
Sentences.Add(Sentence1);

SpeechManager->StartSentenceArraySequence(Sentences);
```

### Handling Audio Requests

```cpp
UFUNCTION()
void AMyActor::HandleAudioRequest(const FSpeechSentence& Sentence, int32 Index)
{
    // Generate or fetch audio for the sentence
    USoundBase* Audio = GenerateTTS(Sentence.Text);
    
    // Provide the audio to the manager
    if (Audio)
    {
        SpeechManager->SetAudioForCurrentSentence(Audio, 1.0f);
    }
    else
    {
        // Skip if audio generation failed
        SpeechManager->MarkCurrentSentenceComplete();
    }
}
```

### Streaming Text Input

```cpp
// Start streaming mode
SpeechManager->StartStreamingPlayback();

// Add text as it arrives
SpeechManager->AddTextToQueue("[1]", "First part of the text");
SpeechManager->AddTextToQueue("[2]", "Second part arrives later");

// Or add individual sentences
SpeechManager->AddSentenceToQueue("This is a complete sentence.");

// Mark stream complete when done
SpeechManager->MarkStreamComplete();
```

### Playback Control

```cpp
// Pause/Resume
SpeechManager->PauseSequence();
SpeechManager->ResumeSequence();

// Skip current sentence
SpeechManager->SkipCurrentSentence();

// Jump to specific sentence
SpeechManager->JumpToSentence(3);

// Stop everything
SpeechManager->StopSequence();

// Get progress
int32 CurrentIndex, TotalCount;
float ProgressPercent;
SpeechManager->GetProgress(CurrentIndex, TotalCount, ProgressPercent);
```

## Blueprint Usage

### Basic Text Playback

1. **Start Text Sequence Node**
   - Input: Text Map (String:String map)
   - Input: Processing Rules (optional)
   - Triggers the sequence start

2. **Audio Request Event**
   ```
   Event OnSentenceAudioRequestAdvanced
   ├─ Sentence (FSpeechSentence)
   ├─ Index (Integer)
   └─ Call your TTS generation logic
       └─ Set Audio For Current Sentence
           ├─ Audio To Play (Sound Base)
           └─ Volume Multiplier (Float)
   ```

### Streaming Example

```
Begin Play
├─ Start Streaming Playback
├─ Add Text To Queue
│   ├─ Key: "[1]"
│   └─ Value: "First text chunk"
├─ Delay (0.5 seconds)
├─ Add Text To Queue
│   ├─ Key: "[2]"
│   └─ Value: "Second text chunk"
└─ Mark Stream Complete
```

### Event Handling

**OnSentenceStartAdvanced**
- Use this to update UI or trigger animations
- Provides current sentence and index

**OnProgressAdvanced**
- Update progress bars
- Provides current index, total count, and percentage

**OnSequenceError**
- Handle errors gracefully
- Provides error message string

### Utility Functions

**Process Text To Sentences (Advanced)**
- Input: Text Map
- Input: Processing Rules
- Output: Array of FSpeechSentence
- Use for pre-processing text

**Detect Text Language**
- Input: Text String
- Output: Boolean (Is Chinese)
- Useful for language-specific processing

## Advanced Features

### Custom Processing Rules

```cpp
// C++ Example
FTextProcessingRules CustomRules;
CustomRules.MinSentenceLength = 10;
CustomRules.MaxSentenceLength = 100;
CustomRules.bSplitLongSentencesAtComma = true;
CustomRules.LongSentenceThreshold = 80;

// For dialogue systems
CustomRules.bMergeShortSentences = false;
CustomRules.bKeepPunctuation = true;
```

### Streaming Configuration

```cpp
// Configure streaming behavior
SpeechManager->StreamingBufferTime = 2.0f;
SpeechManager->MinSentencesBeforeStart = 3;
SpeechManager->bAutoStartStreaming = true;
```

### Error Handling

```cpp
// Bind to error event
SpeechManager->OnSequenceError.AddLambda([](const FString& Error) {
    UE_LOG(LogTemp, Error, TEXT("Speech Sequence Error: %s"), *Error);
});

// Configure timeout behavior
SpeechManager->MaxWaitTimeForAudio = 15.0f;
SpeechManager->bAutoSkipOnAudioTimeout = true;
```

## Best Practices

### 1. Audio Generation Strategy
- Generate audio asynchronously to avoid blocking
- Cache generated audio when possible
- Implement fallback for generation failures

### 2. Text Preprocessing
- Clean HTML tags and special characters
- Validate text before processing
- Use appropriate language detection

### 3. Memory Management
- Clear sentence queues when done
- Destroy the manager actor when not needed
- Limit queue sizes for streaming

### 4. Performance Optimization
```cpp
// Pre-process large texts
TArray<FSpeechSentence> PreprocessedSentences = 
    USpeechSequencerBPLibrary::ProcessTextToSentencesAdvanced(TextMap, Rules);

// Start generating audio in advance
for (const FSpeechSentence& Sentence : PreprocessedSentences)
{
    AsyncGenerateTTS(Sentence.Text);
}
```

### 5. UI Integration
- Show sentence highlighting
- Display progress bars
- Provide skip/pause controls
- Show current sentence text

## FAQ

**Q: How do I integrate with my TTS service?**
A: Bind to the `OnSentenceAudioRequestAdvanced` event and call your TTS API. Once audio is ready, call `SetAudioForCurrentSentence`.

**Q: Can I use pre-generated audio files?**
A: Yes, store the file path in `FSpeechSentence.AudioPath` and load it when requested.

**Q: How do I handle multiple languages?**
A: Use `IsChineseText` to detect language, then apply appropriate processing rules and TTS engines.

**Q: What happens if audio generation fails?**
A: Call `MarkCurrentSentenceComplete` to skip the sentence, or set `bAutoSkipOnAudioTimeout` to handle automatically.

**Q: Can I modify sentences during playback?**
A: For dynamic content, use the streaming API to add sentences on-the-fly.

**Q: How do I sync subtitles?**
A: Use `OnSentenceStartAdvanced` and `GetCurrentSentence` to display current text.

## Support

For issues, feature requests, or questions:
- Check the example project included with the plugin
- Review the Blueprint function tooltips
- Contact support with your invoice number

---

*Speech Sequencer v1.0 - Making text come alive in Unreal Engine 5*