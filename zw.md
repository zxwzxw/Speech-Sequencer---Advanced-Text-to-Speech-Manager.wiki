# Speech Sequencer 插件使用文档

## 目录
- [[概述](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#%E6%A6%82%E8%BF%B0)](#概述)
- [[安装说明](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#%E5%AE%89%E8%A3%85%E8%AF%B4%E6%98%8E)](#安装说明)
- [[核心组件](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#%E6%A0%B8%E5%BF%83%E7%BB%84%E4%BB%B6)](#核心组件)
- [[快速开始](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B)](#快速开始)
- [[C++使用指南](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#c%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97)](#c使用指南)
- [[蓝图使用指南](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#%E8%93%9D%E5%9B%BE%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97)](#蓝图使用指南)
- [[高级功能](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#%E9%AB%98%E7%BA%A7%E5%8A%9F%E8%83%BD)](#高级功能)
- [[最佳实践](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#%E6%9C%80%E4%BD%B3%E5%AE%9E%E8%B7%B5)](#最佳实践)
- [[常见问题](https://c.azs.ai/chat/8983cbab-d0be-4862-8419-d3a4ec63810d#%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)](#常见问题)

## 概述

Speech Sequencer 是一款强大的虚幻引擎5文字转语音管理插件，提供智能文本处理、句子分割和音频播放序列管理功能。它可以与任何TTS解决方案无缝配合使用。

### 主要特性
- 中英文智能断句
- 实时流式文本支持
- 全面的播放控制
- 事件驱动架构
- 蓝图友好API

## 安装说明

1. 将 `SpeechSequencer` 文件夹复制到项目的 `Plugins` 目录
2. 重新生成项目文件
3. 在项目设置中启用插件
4. 在项目的 `.Build.cs` 文件中添加模块依赖：

```csharp
PublicDependencyModuleNames.AddRange(new string[] { 
    "Core", 
    "CoreUObject", 
    "Engine", 
    "SpeechSequencer" 
});
```

## 核心组件

### ASpeechSequencerManager
管理整个语音序列系统的主要Actor类。

### FSpeechSentence
表示单个句子及其元数据的结构体：
- `Text` - 句子文本
- `Duration` - 音频时长
- `bProcessed` - 处理状态
- `AudioPath` - 音频文件路径
- `SourceKey` - 来源标识符

### FTextProcessingRules
文本处理规则配置结构体：
- `MinSentenceLength` - 最小句子长度（默认：3）
- `MaxSentenceLength` - 最大句子长度（默认：150）
- `bKeepPunctuation` - 保留标点符号（默认：true）
- `bMergeShortSentences` - 合并短句（默认：true）
- `ShortSentenceThreshold` - 短句阈值（默认：10）
- `bSplitLongSentencesAtComma` - 在逗号处分割长句（默认：true）
- `LongSentenceThreshold` - 长句阈值（默认：100）

## 快速开始

### 基础设置（蓝图）

1. **创建管理器**
   - 在关卡中添加 `SpeechSequencerManager` Actor
   - 或在蓝图中动态生成

2. **配置设置**
   ```
   设置句子间延迟：0.3
   设置音频最大等待时间：30.0
   设置音频超时自动跳过：true
   ```

3. **绑定事件**
   - `OnSentenceStartAdvanced` - 句子开始时触发
   - `OnSentenceAudioRequestAdvanced` - 需要音频时触发
   - `OnSentenceCompleteAdvanced` - 句子完成时触发
   - `OnAllSentencesComplete` - 所有句子完成时触发

### 基础设置（C++）

```cpp
// 在您的Actor或GameMode中
UPROPERTY()
ASpeechSequencerManager* SpeechManager;

void AMyActor::BeginPlay()
{
    Super::BeginPlay();
    
    // 生成管理器
    SpeechManager = GetWorld()->SpawnActor<ASpeechSequencerManager>();
    
    // 绑定事件
    SpeechManager->OnSentenceAudioRequestAdvanced.AddDynamic(
        this, &AMyActor::HandleAudioRequest);
    SpeechManager->OnAllSentencesComplete.AddDynamic(
        this, &AMyActor::HandleSequenceComplete);
}
```

## C++使用指南

### 启动文本序列

```cpp
// 方法1：使用文本映射
TMap<FString, FString> TextMap;
TextMap.Add("[1]", "你好，这是第一句话。");
TextMap.Add("[2]", "这是第二句话！");

FTextProcessingRules Rules;
Rules.MinSentenceLength = 5;
Rules.bMergeShortSentences = true;

SpeechManager->StartTextSequence(TextMap, Rules);

// 方法2：使用句子数组
TArray<FSpeechSentence> Sentences;
FSpeechSentence Sentence1;
Sentence1.Text = "这是一个测试句子。";
Sentences.Add(Sentence1);

SpeechManager->StartSentenceArraySequence(Sentences);
```

### 处理音频请求

```cpp
UFUNCTION()
void AMyActor::HandleAudioRequest(const FSpeechSentence& Sentence, int32 Index)
{
    // 为句子生成或获取音频
    USoundBase* Audio = GenerateTTS(Sentence.Text);
    
    // 将音频提供给管理器
    if (Audio)
    {
        SpeechManager->SetAudioForCurrentSentence(Audio, 1.0f);
    }
    else
    {
        // 如果音频生成失败则跳过
        SpeechManager->MarkCurrentSentenceComplete();
    }
}
```

### 流式文本输入

```cpp
// 开始流式模式
SpeechManager->StartStreamingPlayback();

// 添加到达的文本
SpeechManager->AddTextToQueue("[1]", "文本的第一部分");
SpeechManager->AddTextToQueue("[2]", "稍后到达的第二部分");

// 或添加独立句子
SpeechManager->AddSentenceToQueue("这是一个完整的句子。");

// 完成时标记流结束
SpeechManager->MarkStreamComplete();
```

### 播放控制

```cpp
// 暂停/恢复
SpeechManager->PauseSequence();
SpeechManager->ResumeSequence();

// 跳过当前句子
SpeechManager->SkipCurrentSentence();

// 跳转到指定句子
SpeechManager->JumpToSentence(3);

// 停止所有播放
SpeechManager->StopSequence();

// 获取进度
int32 CurrentIndex, TotalCount;
float ProgressPercent;
SpeechManager->GetProgress(CurrentIndex, TotalCount, ProgressPercent);
```

## 蓝图使用指南

### 基础文本播放

1. **启动文本序列节点**
   - 输入：文本映射（字符串:字符串映射）
   - 输入：处理规则（可选）
   - 触发序列开始

2. **音频请求事件**
   ```
   事件 OnSentenceAudioRequestAdvanced
   ├─ 句子 (FSpeechSentence)
   ├─ 索引 (整数)
   └─ 调用您的TTS生成逻辑
       └─ 为当前句子设置音频
           ├─ 要播放的音频 (Sound Base)
           └─ 音量倍数 (浮点)
   ```

### 流式处理示例

```
开始播放
├─ 开始流式播放
├─ 添加文本到队列
│   ├─ 键："[1]"
│   └─ 值："第一段文本"
├─ 延迟（0.5秒）
├─ 添加文本到队列
│   ├─ 键："[2]"
│   └─ 值："第二段文本"
└─ 标记流完成
```

### 事件处理

**OnSentenceStartAdvanced**
- 用于更新UI或触发动画
- 提供当前句子和索引

**OnProgressAdvanced**
- 更新进度条
- 提供当前索引、总数和百分比

**OnSequenceError**
- 优雅地处理错误
- 提供错误消息字符串

### 实用函数

**高级文本处理成句子**
- 输入：文本映射
- 输入：处理规则
- 输出：FSpeechSentence数组
- 用于预处理文本

**检测文本语言**
- 输入：文本字符串
- 输出：布尔值（是否为中文）
- 用于特定语言处理

## 高级功能

### 自定义处理规则

```cpp
// C++示例
FTextProcessingRules CustomRules;
CustomRules.MinSentenceLength = 10;
CustomRules.MaxSentenceLength = 100;
CustomRules.bSplitLongSentencesAtComma = true;
CustomRules.LongSentenceThreshold = 80;

// 对话系统专用
CustomRules.bMergeShortSentences = false;
CustomRules.bKeepPunctuation = true;
```

### 流式配置

```cpp
// 配置流式行为
SpeechManager->StreamingBufferTime = 2.0f;
SpeechManager->MinSentencesBeforeStart = 3;
SpeechManager->bAutoStartStreaming = true;
```

### 错误处理

```cpp
// 绑定错误事件
SpeechManager->OnSequenceError.AddLambda([](const FString& Error) {
    UE_LOG(LogTemp, Error, TEXT("语音序列错误：%s"), *Error);
});

// 配置超时行为
SpeechManager->MaxWaitTimeForAudio = 15.0f;
SpeechManager->bAutoSkipOnAudioTimeout = true;
```

## 最佳实践

### 1. 音频生成策略
- 异步生成音频以避免阻塞
- 尽可能缓存生成的音频
- 实现生成失败的备用方案

### 2. 文本预处理
- 清理HTML标签和特殊字符
- 处理前验证文本
- 使用适当的语言检测

### 3. 内存管理
- 完成后清空句子队列
- 不需要时销毁管理器Actor
- 限制流式处理的队列大小

### 4. 性能优化
```cpp
// 预处理大文本
TArray<FSpeechSentence> PreprocessedSentences = 
    USpeechSequencerBPLibrary::ProcessTextToSentencesAdvanced(TextMap, Rules);

// 提前开始生成音频
for (const FSpeechSentence& Sentence : PreprocessedSentences)
{
    AsyncGenerateTTS(Sentence.Text);
}
```

### 5. UI集成
- 显示句子高亮
- 显示进度条
- 提供跳过/暂停控制
- 显示当前句子文本

## 常见问题

**问：如何集成我的TTS服务？**
答：绑定 `OnSentenceAudioRequestAdvanced` 事件并调用您的TTS API。音频准备好后，调用 `SetAudioForCurrentSentence`。

**问：可以使用预生成的音频文件吗？**
答：可以，将文件路径存储在 `FSpeechSentence.AudioPath` 中，并在请求时加载。

**问：如何处理多语言？**
答：使用 `IsChineseText` 检测语言，然后应用适当的处理规则和TTS引擎。

**问：音频生成失败怎么办？**
答：调用 `MarkCurrentSentenceComplete` 跳过句子，或设置 `bAutoSkipOnAudioTimeout` 自动处理。

**问：可以在播放期间修改句子吗？**
答：对于动态内容，使用流式API实时添加句子。

**问：如何同步字幕？**
答：使用 `OnSentenceStartAdvanced` 和 `GetCurrentSentence` 显示当前文本。

## 技术支持

如有问题、功能请求或疑问：
- 查看插件附带的示例项目
- 查看蓝图函数工具提示
- 凭购买凭证联系技术支持

---

*Speech Sequencer v1.0 - 让文字在虚幻引擎5中活起来*