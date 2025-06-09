SpeechSequencer 模块使用指南
目录
[简介](https://docs.google.com/document/d/1XFt4CUuq8EP0_vpS4d6v905KMjkcCTSPj3yUFCeogIg/edit#bookmark=id.q0osdoa4ny8j)
[核心概念](https://docs.google.com/document/d/1XFt4CUuq8EP0_vpS4d6v905KMjkcCTSPj3yUFCeogIg/edit#bookmark=id.45xru5f13efq)
[快速开始：在蓝图中设置](https://docs.google.com/document/d/1XFt4CUuq8EP0_vpS4d6v905KMjkcCTSPj3yUFCeogIg/edit#bookmark=id.bmhd4cqrny1i)
[蓝图使用详解](https://docs.google.com/document/d/1XFt4CUuq8EP0_vpS4d6v905KMjkcCTSPj3yUFCeogIg/edit#bookmark=id.ekyn6cfymolf)
[4.1 基础播放流程（一次性文本）](https://docs.google.com/document/d/1XFt4CUuq8EP0_vpS4d6v905KMjkcCTSPj3yUFCeogIg/edit#bookmark=id.isak1j84ko7s)
[4.2 流式播放流程（增量文本）](https://docs.google.com/document/d/1XFt4CUuq8EP0_vpS4d6v905KMjkcCTSPj3yUFCeogIg/edit#bookmark=id.t16f7p35kebz)
[4.3 控制与状态查询](https://docs.google.com/document/d/1XFt4CUuq8EP0_vpS4d6v905KMjkcCTSPj3yUFCeogIg/edit#bookmark=id.9miy5b1f1qji)
[4.4 事件绑定](https://docs.google.com/document/d/1XFt4CUuq8EP0_vpS4d6v905KMjkcCTSPj3yUFCeogIg/edit#bookmark=id.bw96z0x2e8e3)
[C++ 使用详解](https://docs.google.com/document/d/1XFt4CUuq8EP0_vpS4d6v905KMjkcCTSPj3yUFCeogIg/edit#bookmark=id.mti1p1ip7v1n)
[5.1 设置与引用](https://docs.google.com/document/d/1XFt4CUuq8EP0_vpS4d6v905KMjkcCTSPj3yUFCeogIg/edit#bookmark=id.p1yzq95fko1f)
[5.2 事件绑定](https://docs.google.com/document/d/1XFt4CUuq8EP0_vpS4d6v905KMjkcCTSPj3yUFCeogIg/edit#bookmark=id.jffe9ojrn64i)
[5.3 调用示例](https://docs.google.com/document/d/1XFt4CUuq8EP0_vpS4d6v905KMjkcCTSPj3yUFCeogIg/edit#bookmark=id.t96buq8y277u)
[配置选项详解](https://docs.google.com/document/d/1XFt4CUuq8EP0_vpS4d6v905KMjkcCTSPj3yUFCeogIg/edit#bookmark=id.1efir8x0tkxw)
[核心数据结构](https://docs.google.com/document/d/1XFt4CUuq8EP0_vpS4d6v905KMjkcCTSPj3yUFCeogIg/edit#bookmark=id.yna3fk1o72e2)
[文本处理工具库](https://docs.google.com/document/d/1XFt4CUuq8EP0_vpS4d6v905KMjkcCTSPj3yUFCeogIg/edit#bookmark=id.gu2qa68njdvl)
1. 简介
SpeechSequencer 是一个功能强大的虚幻引擎模块，旨在管理和播放文本序列对应的语音。它可以将大段文本智能地分割成句子，并按顺序、带停顿地播放。其核心优势在于支持流式输入，能够一边接收语言模型（LLM）生成的文本片段，一边进行近乎实时的语音合成和播放，非常适合用于打造动态、自然的 NPC 对话系统。
主要功能:
智能断句: 根据中英文标点、括号、引号等规则将文本分割为句子。
序列播放: 按顺序管理和播放句子队列。
流式处理: 支持增量添加文本，实现边生成边播放的效果。
事件驱动: 提供丰富的事件回调（如句子开始、请求音频、句子结束），便于与外部 TTS 系统集成。
灵活控制: 支持暂停、恢复、停止、跳转和跳过等播放控制。
2. 核心概念
ASpeechSequencerManager: 模块的核心 Actor。你需要将它放置在场景中。所有播放逻辑、状态管理和事件都由它负责。
FSpeechSentence: 代表一个句子的结构体，包含文本、时长等信息。
FTextProcessingRules: 用于配置文本断句规则的结构体。
ESpeechSequencerState: 管理器的状态枚举，包括 Idle（空闲）、Playing（播放中）、Paused（已暂停）、WaitingForAudio（等待音频）等。
3. 快速开始：在蓝图中设置
添加 Actor: 在你的场景中放置一个 ASpeechSequencerManager Actor。你可以直接在 Place Actors 面板中搜索 SpeechSequencerManager 并拖入场景。
获取引用: 在你需要控制播放的蓝图（例如，玩家控制器或关卡蓝图）中，使用 Get Actor Of Class 节点获取场景中 SpeechSequencerManager 的引用，并将其保存为一个变量以便后续使用。


配置TTS: SpeechSequencerManager 本身不生成音频，它只负责管理文本序列和播放时机。你需要一个外部的文本转语音（TTS）服务。当 SpeechSequencerManager 请求播放一个句子时，你需要调用 TTS 服务生成音频数据（USoundBase），然后将该音频交回给管理器进行播放。
4. 蓝图使用详解
4.1 基础播放流程（一次性文本）
适用于一次性获得所有文本的场景。
流程:
准备文本: 将你的文本整理成一个 TMap<FString, FString>（字符串到字符串的映射）。Key 是每个文本片段的唯一标识（如 "0", "1", "2"），Value 是文本内容。
开始序列: 调用 Start Text Sequence 函数，传入准备好的文本 Map。
监听音频请求: 绑定到 On Sentence Audio Request Advanced 事件。当该事件触发时，它会提供需要转换为语音的句子 FSpeechSentence。
生成并设置音频: 在事件处理逻辑中，调用你的 TTS 服务。当 TTS 服务返回 USoundBase 音频资源后，立即调用 Set Audio For Current Sentence 将其交给管理器播放。
结束: 管理器会自动处理后续句子的播放和结束事件。
示例蓝图:

左侧: BeginPlay 事件触发后，创建一个文本 Map，然后调用 Start Text Sequence。
右侧: 绑定 OnSentenceAudioRequestAdvanced 事件。事件触发后，调用自定义的 TTS 函数（例如 RequestTTSAudio），并在其完成后，将生成的 Sound Wave 传入 Set Audio For Current Sentence。
4.2 流式播放流程（增量文本）
适用于从 LLM 等服务逐步接收文本片段的场景。
流程:
接收文本片段: 当你的系统从外部服务接收到一个文本片段时（例如，"我是"、"通义千问"），调用 Add Text To Queue 函数，将该片段添加到管理器的内部累加器中。
（可选）开始播放:
如果 bAutoStartStreaming（自动开始流式播放）为 true，当管理器凑齐了足够的可播放句子（数量由 MinSentencesBeforeStart 定义）时，它会自动开始播放。
如果为 false，你需要手动调用 Start Streaming Playback 来启动播放。
监听并提供音频: 与基础流程一样，绑定 On Sentence Audio Request Advanced 事件，并在收到请求时提供音频。
标记流结束: 当所有文本片段都接收完毕后，必须调用 Mark Stream Complete 函数。这会通知管理器处理内部累加器中剩余的最后文本，并确保整个序列能够完整结束。
示例蓝图:

左侧: 自定义事件 OnReceivedStreamChunk 被外部调用时，它将文本片段送入 Add Text To Queue。
中间: 另一个自定义事件 OnStreamFinished 被调用时，它调用 Mark Stream Complete。
右侧: 音频请求的处理逻辑与基础流程完全相同。
4.3 控制与状态查询
你可以随时调用以下函数来控制播放流程：
Pause Sequence: 暂停播放。
Resume Sequence: 恢复播放。
Stop Sequence: 完全停止并重置播放器。
Skip Current Sentence: 跳过当前正在播放或等待的句子。
Jump To Sentence: 跳转到指定索引的句子。
Get Progress: 获取当前播放进度（当前索引、总句数、百分比）。
GetCurrentState: 获取当前的播放状态（ESpeechSequencerState）。
4.4 事件绑定
ASpeechSequencerManager 提供了一系列事件委托，你可以在蓝图中绑定它们以实现自定义逻辑：
OnSentenceStartAdvanced: 在每个句子即将开始处理时触发。
OnSentenceAudioRequestAdvanced: （核心事件） 当需要将一个句子转换为音频时触发。
OnSentenceCompleteAdvanced: 在每个句子（包括静音时间）播放完成后触发。
OnAllSentencesComplete: 在整个序列播放完毕后触发。
OnProgressAdvanced: 播放进度更新时触发。
OnSequenceError: 发生错误时触发。
OnStreamingStatusChanged: 在流式模式下，待处理的句子队列变化时触发。
5. C++ 使用详解
5.1 设置与引用
首先，在你的 build.cs 文件中添加 SpeechSequencer 模块依赖：
PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "SpeechSequencer" });


在你的 C++ 类中，包含头文件并获取 ASpeechSequencerManager 的引用：
// MyActor.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "SpeechSequencerManager.h" // 包含头文件
#include "MyActor.generated.h"

UCLASS()
class YOURPROJECT_API AMyActor : public AActor
{
    GENERATED_BODY()
public:
    AMyActor();

protected:
    virtual void BeginPlay() override;

    UPROPERTY(EditAnywhere, Category = "MyActor")
    ASpeechSequencerManager* SequencerManager;

    UFUNCTION()
    void HandleAudioRequest(const FSpeechSentence& Sentence, int32 Index);
};


在 .cpp 文件中，你可以通过 TActorIterator 或其他方式获取引用。
5.2 事件绑定
在 BeginPlay 或其他初始化函数中，使用 AddDynamic 或 AddUObject 绑定事件：
// MyActor.cpp
#include "MyActor.h"
#include "EngineUtils.h" // For TActorIterator

AMyActor::AMyActor()
{
    PrimaryActorTick.bCanEverTick = true;
}

void AMyActor::BeginPlay()
{
    Super::BeginPlay();

    // 查找场景中的 Manager
    if (!SequencerManager)
    {
        for (TActorIterator<ASpeechSequencerManager> It(GetWorld()); It; ++It)
        {
            SequencerManager = *It;
            break;
        }
    }
    
    if (SequencerManager)
    {
        SequencerManager->OnSentenceAudioRequestAdvanced.AddDynamic(this, &AMyActor::HandleAudioRequest);
        // ... 绑定其他事件
    }
}

void AMyActor::HandleAudioRequest(const FSpeechSentence& Sentence, int32 Index)
{
    // 异步调用你的 C++ TTS 服务
    // FYourTTSService::Get()->RequestAudio(Sentence.Text, [this](USoundBase* soundAsset)
    // {
    //     if (soundAsset && SequencerManager)
    //     {
    //         SequencerManager->SetAudioForCurrentSentence(soundAsset, 1.0f);
    //     }
    // });
}


5.3 调用示例
基础播放:
void AMyActor::StartDialogue()
{
    if (!SequencerManager) return;

    TMap<FString, FString> TextMap;
    TextMap.Add(TEXT("0"), TEXT("你好，我是奥德赛。"));
    TextMap.Add(TEXT("1"), TEXT("很高兴认识你。"));

    FTextProcessingRules Rules; // 使用默认规则
    SequencerManager->StartTextSequence(TextMap, Rules);
}


流式播放:
// 当收到流式数据时调用此函数
void AMyActor::ReceiveStreamedChunk(const FString& Key, const FString& Chunk)
{
    if (SequencerManager)
    {
        SequencerManager->AddTextToQueue(Key, Chunk);
    }
}

// 当确认数据流结束时调用此函数
void AMyActor::FinalizeStream()
{
    if (SequencerManager)
    {
        SequencerManager->MarkStreamComplete();
    }
}


6. 配置选项详解
你可以在 ASpeechSequencerManager Actor 的 Details 面板中直接调整以下参数：
Config (常规配置)
Delay Between Sentences: 每个句子播放完后到下一个句子开始前的延迟时间（秒）。
Max Wait Time For Audio: 请求音频后，等待 SetAudioForCurrentSentence 被调用的最长时间。超时后会根据 bAutoSkipOnAudioTimeout 的设置决定是跳过还是报错。
bAuto Skip On Audio Timeout: 如果为 true，音频生成超时后会自动跳到下一句。
Audio Duration Multiplier: 音频时长乘数，可用于微调静音播放或基于时长的逻辑。
Streaming Config (流式配置)
Min Sentences Before Start: 在流式模式下，至少需要凑齐多少个句子才能开始自动播放。
bAuto Start Streaming: 如果为 true，一旦满足 MinSentencesBeforeStart 的条件，将自动开始播放。
Stream Check Interval: （内部使用）检查流状态的间隔。
7. 核心数据结构
FSpeechSentence
USTRUCT(BlueprintType)
struct FSpeechSentence
{
    UPROPERTY(BlueprintReadWrite, EditAnywhere)
    FString Text; // 句子文本内容

    UPROPERTY(BlueprintReadWrite, EditAnywhere)
    float Duration; // 音频时长

    UPROPERTY(BlueprintReadWrite, EditAnywhere)
    bool bProcessed; // 是否已被处理

    UPROPERTY(BlueprintReadWrite, EditAnywhere)
    FString AudioPath; // (可选) 音频路径

    UPROPERTY(BlueprintReadWrite, EditAnywhere)
    FString SourceKey; // 来源文本片段的Key
};


FTextProcessingRules
USTRUCT(BlueprintType)
struct FTextProcessingRules
{
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    int32 MinSentenceLength; // 句子被视为有效的最小长度

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    int32 MaxSentenceLength; // (内部使用) 句子最大长度

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    bool bMergeShortSentences; // 是否合并过短的句子

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    int32 ShortSentenceThreshold; // 短句合并的阈值

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    bool bSplitLongSentencesAtComma; // 是否在逗号处分割长句

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    int32 LongSentenceThreshold; // 长句分割的阈值
};


8. 文本处理工具库
USpeechSequencerBPLibrary 提供了一系列静态蓝图函数，它们主要被管理器内部使用，但你也可以将它们用于其他目的：
Process Text To Sentences (Advanced): 将 TMap 文本处理成句子数组。
Smart Split Sentences (Enhanced): 核心的智能断句函数。
Clean Text: 清理文本中的HTML标签、多余空格和重复标点。
Validate Sentence: 根据规则验证句子是否有效。