<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SpeechSequencer 插件使用文档</h1>
<h2>概述</h2>
<p>SpeechSequencer 是一个强大的 Unreal Engine 插件，专门用于处理文本到语音（TTS）的序列化播放。它提供了智能的文本断句、音频播放管理、流式输入支持等功能，特别适合用于对话系统、语音助手、有声读物等应用场景。</p>
<h2>主要特性</h2>
<ul>
<li>🎯 <strong>智能文本断句</strong>：支持中英文混合文本的智能断句处理</li>
<li>🔊 <strong>音频序列管理</strong>：自动管理音频播放序列，支持暂停、恢复、跳转等操作</li>
<li>🌊 <strong>流式输入支持</strong>：支持实时流式文本输入，边接收边处理</li>
<li>📢 <strong>丰富的事件系统</strong>：提供完整的事件委托，方便追踪播放状态</li>
<li>⚙️ <strong>灵活的配置选项</strong>：支持自定义断句规则、播放间隔等参数</li>
</ul>
<h2>快速开始</h2>
<h3>蓝图使用方式</h3>
<h4>1. 基础使用流程</h4>
<pre><code>1. 在关卡中放置 SpeechSequencerManager Actor
2. 准备文本内容（TMap&lt;String, String&gt; 格式）
3. 调用 StartTextSequence 开始处理
4. 监听 OnSentenceAudioRequestAdvanced 事件
5. 生成 TTS 音频后调用 SetAudioForCurrentSentence
</code></pre>
<h4>2. 创建 Manager</h4>
<p>在蓝图中创建 SpeechSequencerManager：</p>
<ul>
<li>在内容浏览器中右键 → 创建蓝图类</li>
<li>选择父类为 <code>SpeechSequencerManager</code></li>
<li>将创建的蓝图拖入关卡中</li>
</ul>
<h4>3. 基础播放示例</h4>
<pre><code>事件图表示例：

[Begin Play] → [Get Speech Sequencer Manager]
                          ↓
                  [Make Map (String→String)]
                          ↓
                  [Add: Key="1" Value="你好，欢迎使用语音序列器。"]
                  [Add: Key="2" Value="这是第二句话。"]
                          ↓
                  [Start Text Sequence]
</code></pre>
<h4>4. 处理音频请求</h4>
<p>绑定音频请求事件：</p>
<pre><code>[Event OnSentenceAudioRequestAdvanced]
            ↓
    [获取 Sentence.Text]
            ↓
    [调用 TTS API 生成音频]
            ↓
    [Set Audio For Current Sentence]
</code></pre>
<h3>C++ 使用方式</h3>
<h4>1. 包含头文件</h4>
<pre><code class="language-cpp">#include "SpeechSequencerManager.h"
#include "SpeechSequencerBPLibrary.h"
</code></pre>
<h4>2. 创建和初始化</h4>
<pre><code class="language-cpp">// 在你的 Actor 或 GameMode 中
ASpeechSequencerManager* SpeechManager = GetWorld()-&gt;SpawnActor&lt;ASpeechSequencerManager&gt;();

// 绑定事件
SpeechManager-&gt;OnSentenceAudioRequestAdvanced.AddDynamic(this, &amp;AMyActor::OnAudioRequested);
SpeechManager-&gt;OnAllSentencesComplete.AddDynamic(this, &amp;AMyActor::OnSequenceComplete);
</code></pre>
<h4>3. 启动序列</h4>
<pre><code class="language-cpp">// 准备文本
TMap&lt;FString, FString&gt; TextMap;
TextMap.Add(TEXT("[1]"), TEXT("欢迎使用语音序列器。"));
TextMap.Add(TEXT("[2]"), TEXT("这是一个强大的文本处理工具。"));

// 设置处理规则
FTextProcessingRules Rules;
Rules.MinSentenceLength = 5;
Rules.MaxSentenceLength = 150;
Rules.bMergeShortSentences = true;

// 开始处理
SpeechManager-&gt;StartTextSequence(TextMap, Rules);
</code></pre>
<h4>4. 处理音频请求</h4>
<pre><code class="language-cpp">void AMyActor::OnAudioRequested(const FSpeechSentence&amp; Sentence, int32 Index)
{
    // 调用你的 TTS 服务
    USoundBase* GeneratedAudio = YourTTSService-&gt;GenerateAudio(Sentence.Text);
    
    // 设置音频
    SpeechManager-&gt;SetAudioForCurrentSentence(GeneratedAudio, 1.0f);
}
</code></pre>
<h2>流式输入使用</h2>
<h3>蓝图流式输入</h3>
<pre><code>[接收到新文本] → [Add Text To Queue]
                    ↓
            [Key="stream_1" Value="新的文本内容"]
                    ↓
            [Start Streaming Playback]（自动开始）

[所有文本接收完毕] → [Mark Stream Complete]
</code></pre>
<h3>C++ 流式输入</h3>
<pre><code class="language-cpp">// 启用流式模式
SpeechManager-&gt;bAutoStartStreaming = true;
SpeechManager-&gt;MinSentencesBeforeStart = 2;

// 添加文本到队列
void OnTextReceived(const FString&amp; Text)
{
    static int32 StreamIndex = 0;
    FString Key = FString::Printf(TEXT("stream_%d"), StreamIndex++);
    SpeechManager-&gt;AddTextToQueue(Key, Text);
}

// 标记流结束
void OnStreamEnd()
{
    SpeechManager-&gt;MarkStreamComplete();
}
</code></pre>
<h2>API 参考</h2>
<h3>主要函数</h3>

函数名 | 说明 | 参数
-- | -- | --
StartTextSequence | 开始处理文本序列 | TextMap, Rules
StartSentenceArraySequence | 直接使用句子数组开始 | Sentences
SetAudioForCurrentSentence | 设置当前句子的音频 | AudioToPlay, VolumeMultiplier
PauseSequence | 暂停播放 | 无
ResumeSequence | 恢复播放 | 无
StopSequence | 停止播放 | 无
JumpToSentence | 跳转到指定句子 | Index


<h2>文本处理规则</h2>
<h3>FTextProcessingRules 结构体</h3>
<pre><code class="language-cpp">// 蓝图中创建规则
Make TextProcessingRules
├── Min Sentence Length: 5
├── Max Sentence Length: 150
├── Keep Punctuation: true
├── Merge Short Sentences: true
├── Short Sentence Threshold: 20
├── Split Long Sentences At Comma: true
└── Long Sentence Threshold: 100
</code></pre>
<h2>最佳实践</h2>
<h3>1. 错误处理</h3>
<p>始终监听错误事件：</p>
<pre><code class="language-cpp">SpeechManager-&gt;OnSequenceError.AddDynamic(this, &amp;AMyActor::OnError);

void AMyActor::OnError(const FString&amp; ErrorMessage)
{
    UE_LOG(LogTemp, Error, TEXT("Speech Error: %s"), *ErrorMessage);
    // 处理错误，例如重试或通知用户
}
</code></pre>
<h3>2. 内存管理</h3>
<ul>
<li>Manager 应该在适当的时候销毁</li>
<li>音频资源使用后应及时释放</li>
<li>避免在句子队列中存储过多数据</li>
</ul>
<h3>3. 性能优化</h3>
<ul>
<li>合理设置断句规则，避免过短或过长的句子</li>
<li>使用流式输入时控制缓冲区大小</li>
<li>批量处理文本而不是逐字符处理</li>
</ul>
<h3>4. UI 集成示例</h3>
<pre><code>[Progress Bar]
    ├── Bind Percent → Get Progress → Progress Percent
    
[Text Block - Current Sentence]
    ├── Bind Text → Get Current Sentence → Text

[Button - Pause/Resume]
    ├── OnClicked → Branch (Is Playing?)
    │   ├── True → Pause Sequence
    │   └── False → Resume Sequence
</code></pre>
<h2>常见问题</h2>
<h3>Q: 如何处理长文本？</h3>
<p>A: 使用流式输入模式，将长文本分段添加：</p>
<pre><code class="language-cpp">// 将长文本分成多个片段
TArray&lt;FString&gt; TextChunks = SplitLongText(LongText, 500);
for (int32 i = 0; i &lt; TextChunks.Num(); i++)
{
    FString Key = FString::Printf(TEXT("chunk_%d"), i);
    SpeechManager-&gt;AddTextToQueue(Key, TextChunks[i]);
}
SpeechManager-&gt;MarkStreamComplete();
</code></pre>
<h3>Q: 如何实现静音播放？</h3>
<p>A: 设置音量为 0：</p>
<pre><code class="language-cpp">SpeechManager-&gt;SetAudioForCurrentSentence(Audio, 0.0f);
</code></pre>
<h3>Q: 如何自定义断句逻辑？</h3>
<p>A: 使用 <code>ProcessSpecialFormatText</code> 或自定义 <code>FTextProcessingRules</code>：</p>
<pre><code class="language-cpp">// 处理特殊格式
TArray&lt;FString&gt; Sentences = USpeechSequencerBPLibrary::ProcessSpecialFormatText(Text);

// 或使用自定义规则
FTextProcessingRules CustomRules;
CustomRules.MinSentenceLength = 10;
CustomRules.bSplitLongSentencesAtComma = false;
</code></pre>
<h2>版本信息</h2>
<ul>
<li>插件版本：1.0</li>
<li>支持引擎版本：5.4.0+</li>
<li>平台支持：Win64</li>
</ul>
<h2>技术支持</h2>
<p>如有问题或建议，请联系：zhoujunhua91@gmail.com</p>
<hr>
<p><em>Copyright (C) odysseyzjh August 2024. All rights reserved.</em></p></body></html><!--EndFragment-->
</body>
</html>