<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SpeechSequencer Plugin Documentation</h1>
<h2>Overview</h2>
<p>SpeechSequencer is a powerful Unreal Engine plugin designed for managing text-to-speech (TTS) serialized playback. It provides intelligent text segmentation, audio playback management, streaming input support, and more, making it ideal for dialogue systems, voice assistants, audiobook applications, and other use cases.</p>
<h2>Key Features</h2>
<ul>
<li>🎯 <strong>Smart Text Segmentation</strong>: Supports intelligent sentence breaking for mixed Chinese and English text</li>
<li>🔊 <strong>Audio Sequence Management</strong>: Automatically manages audio playback sequences with pause, resume, and skip functionality</li>
<li>🌊 <strong>Streaming Input Support</strong>: Real-time streaming text input with on-the-fly processing</li>
<li>📢 <strong>Rich Event System</strong>: Complete event delegates for tracking playback status</li>
<li>⚙️ <strong>Flexible Configuration</strong>: Customizable sentence breaking rules, playback intervals, and other parameters</li>
</ul>
<h2>Quick Start</h2>
<h3>Blueprint Usage</h3>
<h4>1. Basic Workflow</h4>
<pre><code>1. Place a SpeechSequencerManager Actor in your level
2. Prepare text content (TMap&lt;String, String&gt; format)
3. Call StartTextSequence to begin processing
4. Listen for OnSentenceAudioRequestAdvanced event
5. Generate TTS audio and call SetAudioForCurrentSentence
</code></pre>
<h4>2. Creating the Manager</h4>
<p>Create a SpeechSequencerManager in Blueprint:</p>
<ul>
<li>Right-click in Content Browser → Create Blueprint Class</li>
<li>Select <code>SpeechSequencerManager</code> as parent class</li>
<li>Drag the created blueprint into your level</li>
</ul>
<h4>3. Basic Playback Example</h4>
<pre><code>Event Graph Example:

[Begin Play] → [Get Speech Sequencer Manager]
                          ↓
                  [Make Map (String→String)]
                          ↓
                  [Add: Key="1" Value="Hello, welcome to Speech Sequencer."]
                  [Add: Key="2" Value="This is the second sentence."]
                          ↓
                  [Start Text Sequence]
</code></pre>
<h4>4. Handling Audio Requests</h4>
<p>Bind the audio request event:</p>
<pre><code>[Event OnSentenceAudioRequestAdvanced]
            ↓
    [Get Sentence.Text]
            ↓
    [Call TTS API to Generate Audio]
            ↓
    [Set Audio For Current Sentence]
</code></pre>
<h3>C++ Usage</h3>
<h4>1. Include Headers</h4>
<pre><code class="language-cpp">#include "SpeechSequencerManager.h"
#include "SpeechSequencerBPLibrary.h"
</code></pre>
<h4>2. Creation and Initialization</h4>
<pre><code class="language-cpp">// In your Actor or GameMode
ASpeechSequencerManager* SpeechManager = GetWorld()-&gt;SpawnActor&lt;ASpeechSequencerManager&gt;();

// Bind events
SpeechManager-&gt;OnSentenceAudioRequestAdvanced.AddDynamic(this, &amp;AMyActor::OnAudioRequested);
SpeechManager-&gt;OnAllSentencesComplete.AddDynamic(this, &amp;AMyActor::OnSequenceComplete);
</code></pre>
<h4>3. Starting a Sequence</h4>
<pre><code class="language-cpp">// Prepare text
TMap&lt;FString, FString&gt; TextMap;
TextMap.Add(TEXT("[1]"), TEXT("Welcome to Speech Sequencer."));
TextMap.Add(TEXT("[2]"), TEXT("This is a powerful text processing tool."));

// Set processing rules
FTextProcessingRules Rules;
Rules.MinSentenceLength = 5;
Rules.MaxSentenceLength = 150;
Rules.bMergeShortSentences = true;

// Start processing
SpeechManager-&gt;StartTextSequence(TextMap, Rules);
</code></pre>
<h4>4. Handling Audio Requests</h4>
<pre><code class="language-cpp">void AMyActor::OnAudioRequested(const FSpeechSentence&amp; Sentence, int32 Index)
{
    // Call your TTS service
    USoundBase* GeneratedAudio = YourTTSService-&gt;GenerateAudio(Sentence.Text);
    
    // Set the audio
    SpeechManager-&gt;SetAudioForCurrentSentence(GeneratedAudio, 1.0f);
}
</code></pre>
<h2>Streaming Input Usage</h2>
<h3>Blueprint Streaming</h3>
<pre><code>[New Text Received] → [Add Text To Queue]
                          ↓
                 [Key="stream_1" Value="New text content"]
                          ↓
                 [Start Streaming Playback] (Auto-starts)

[All Text Received] → [Mark Stream Complete]
</code></pre>
<h3>C++ Streaming</h3>
<pre><code class="language-cpp">// Enable streaming mode
SpeechManager-&gt;bAutoStartStreaming = true;
SpeechManager-&gt;MinSentencesBeforeStart = 2;

// Add text to queue
void OnTextReceived(const FString&amp; Text)
{
    static int32 StreamIndex = 0;
    FString Key = FString::Printf(TEXT("stream_%d"), StreamIndex++);
    SpeechManager-&gt;AddTextToQueue(Key, Text);
}

// Mark stream end
void OnStreamEnd()
{
    SpeechManager-&gt;MarkStreamComplete();
}
</code></pre>
<h2>API Reference</h2>
<h3>Main Functions</h3>

Function | Description | Parameters
-- | -- | --
StartTextSequence | Start processing text sequence | TextMap, Rules
StartSentenceArraySequence | Start with sentence array directly | Sentences
SetAudioForCurrentSentence | Set audio for current sentence | AudioToPlay, VolumeMultiplier
PauseSequence | Pause playback | None
ResumeSequence | Resume playback | None
StopSequence | Stop playback | None
JumpToSentence | Jump to specific sentence | Index


<h2>Text Processing Rules</h2>
<h3>FTextProcessingRules Structure</h3>
<pre><code class="language-cpp">// Creating rules in Blueprint
Make TextProcessingRules
├── Min Sentence Length: 5
├── Max Sentence Length: 150
├── Keep Punctuation: true
├── Merge Short Sentences: true
├── Short Sentence Threshold: 20
├── Split Long Sentences At Comma: true
└── Long Sentence Threshold: 100
</code></pre>
<h2>Best Practices</h2>
<h3>1. Error Handling</h3>
<p>Always listen for error events:</p>
<pre><code class="language-cpp">SpeechManager-&gt;OnSequenceError.AddDynamic(this, &amp;AMyActor::OnError);

void AMyActor::OnError(const FString&amp; ErrorMessage)
{
    UE_LOG(LogTemp, Error, TEXT("Speech Error: %s"), *ErrorMessage);
    // Handle error, e.g., retry or notify user
}
</code></pre>
<h3>2. Memory Management</h3>
<ul>
<li>Destroy Manager at appropriate times</li>
<li>Release audio resources promptly after use</li>
<li>Avoid storing excessive data in sentence queue</li>
</ul>
<h3>3. Performance Optimization</h3>
<ul>
<li>Set reasonable sentence breaking rules to avoid overly short or long sentences</li>
<li>Control buffer size when using streaming input</li>
<li>Process text in batches rather than character by character</li>
</ul>
<h3>4. UI Integration Example</h3>
<pre><code>[Progress Bar]
    ├── Bind Percent → Get Progress → Progress Percent
    
[Text Block - Current Sentence]
    ├── Bind Text → Get Current Sentence → Text

[Button - Pause/Resume]
    ├── OnClicked → Branch (Is Playing?)
    │   ├── True → Pause Sequence
    │   └── False → Resume Sequence
</code></pre>
<h2>FAQ</h2>
<h3>Q: How to handle long texts?</h3>
<p>A: Use streaming input mode and add long text in segments:</p>
<pre><code class="language-cpp">// Split long text into chunks
TArray&lt;FString&gt; TextChunks = SplitLongText(LongText, 500);
for (int32 i = 0; i &lt; TextChunks.Num(); i++)
{
    FString Key = FString::Printf(TEXT("chunk_%d"), i);
    SpeechManager-&gt;AddTextToQueue(Key, TextChunks[i]);
}
SpeechManager-&gt;MarkStreamComplete();
</code></pre>
<h3>Q: How to implement silent playback?</h3>
<p>A: Set volume to 0:</p>
<pre><code class="language-cpp">SpeechManager-&gt;SetAudioForCurrentSentence(Audio, 0.0f);
</code></pre>
<h3>Q: How to customize sentence breaking logic?</h3>
<p>A: Use <code>ProcessSpecialFormatText</code> or customize <code>FTextProcessingRules</code>:</p>
<pre><code class="language-cpp">// Process special format
TArray&lt;FString&gt; Sentences = USpeechSequencerBPLibrary::ProcessSpecialFormatText(Text);

// Or use custom rules
FTextProcessingRules CustomRules;
CustomRules.MinSentenceLength = 10;
CustomRules.bSplitLongSentencesAtComma = false;
</code></pre>
<h2>Version Information</h2>
<ul>
<li>Plugin Version: 1.0</li>
<li>Supported Engine Version: 5.4.0+</li>
<li>Platform Support: Win64</li>
</ul>
<h2>Technical Support</h2>
<p>For questions or suggestions, please contact: zhoujunhua91@gmail.com</p>
<hr>
<p><em>Copyright (C) odysseyzjh August 2024. All rights reserved.</em></p></body></html><!--EndFragment-->
</body>
</html>