# SpeechSequencer 语音序列播放插件 - 中文使用手册

## 🌟 插件简介

SpeechSequencer 是一款专业的虚幻引擎插件，专为**语音序列播放管理**而设计。它能够智能地将文本分割成句子，并按顺序管理每个句子的音频播放。

**⚠️ 重要提示：本插件不包含语音合成功能！** 您需要自行准备音频文件或接入第三方TTS服务（如百度语音、讯飞、Azure等）。

### 核心功能
- 🎯 **智能文本处理**：自动将长文本分割成合适的句子
- 🚀 **流式输入支持**：实时接收并处理文本（适合AI对话）
- 🎵 **音频管理**：顺序播放、暂停、跳转等完整控制
- 🔧 **性能优化**：异步处理、多线程支持、智能缓存

### 适用场景
- 游戏NPC对话系统
- AI语音助手集成
- 有声读物播放器
- 教学软件旁白系统
- 实时字幕显示

## 📚 快速开始指南

### 第1步：准备工作
1. 将插件安装到项目的 `Plugins` 文件夹
2. 重启虚幻引擎，在插件管理器中启用 SpeechSequencer

### 第2步：添加管理器到场景
1. 在内容浏览器中搜索 `SpeechSequencerManager`
2. 将其拖入您的关卡（位置不重要）
3. 这是整个系统的核心管理器

### 第3步：创建基础蓝图
```
创建新蓝图 → 选择Actor类 → 打开事件图表
```

### 第4步：连接核心事件（最重要！）
```
Begin Play
    ↓
获取 SpeechSequencerManager 引用
    ↓
绑定事件 On Sentence Audio Request Advanced
    ↓
在事件中：
    ├─ 获取句子文本 (Sentence.Text)
    ├─ 调用您的TTS服务生成音频
    └─ 调用 Set Audio For Current Sentence
```

## 🎮 蓝图使用详解

### 📊 节点总览

**总计 39 个蓝图节点，分为以下类别：**

1. **文本处理类** (10个节点)
2. **播放控制类** (9个节点)
3. **流式输入类** (9个节点)
4. **状态查询类** (9个节点)
5. **配置管理类** (2个节点)

### 📋 完整节点列表

#### 一、文本处理类节点（10个）

##### 1. **Process Text To Sentences (Advanced)**
- **说明**：将文本Map智能转换为句子数组，支持复杂断句规则
- **输入**:
  - Text Map: 键值对文本 (如 "1"→"第一段文字")
  - Rules: 处理规则
- **输出**: 句子数组
- **使用场景**: 处理完整对话或文章

##### 2. **Split Text To Sentences**
- **说明**：将单个长文本分割成句子数组
- **输入**: 
  - Text: 要分割的文本
  - Rules: 处理规则
- **输出**: 字符串数组
- **使用场景**: 处理单段文字

##### 3. **Clean Text**
- **说明**：清理文本中的多余空格、HTML标签、重复标点
- **输入**: 原始文本
- **输出**: 清理后的文本
- **使用场景**: 预处理网页或用户输入

##### 4. **Smart Split Sentences (Enhanced)**
- **说明**：智能断句，考虑引号、括号、缩写等特殊情况
- **输入**: 
  - Text: 文本
  - Rules: 断句规则
- **输出**: 句子数组
- **使用场景**: 需要精确断句的场合

##### 5. **Detect Text Language**
- **说明**：检测文本是否为中文（超过30%中文字符）
- **输入**: Text 文本
- **输出**: 布尔值
- **使用场景**: 多语言处理

##### 6. **Validate Sentence**
- **说明**：验证句子是否符合播放要求
- **输入**: 
  - Sentence: 句子
  - Rules: 验证规则
- **输出**: 布尔值
- **使用场景**: 过滤太短的句子

##### 7. **Process Special Format Text**
- **说明**：处理编号列表等特殊格式
- **输入**: Text 文本
- **输出**: 句子数组
- **使用场景**: 处理"1. xxx 2. xxx"格式的文本

##### 8. **Clear Text Cache**
- **说明**：清空文本处理缓存
- **使用场景**: 释放内存

##### 9. **Get Cache Size**
- **说明**：获取当前缓存大小
- **输出**: 整数
- **使用场景**: 性能监控

##### 10. **Generate New UUID**
- **说明**：生成唯一标识符
- **输出**: UUID字符串
- **使用场景**: 为文本片段生成唯一键

#### 二、播放控制类节点（9个）

##### 11. **Start Text Sequence**
- **说明**：开始播放完整文本序列（非流式）
- **输入**: 
  - Text Map: 文本映射
  - Rules: 处理规则
- **使用场景**: 播放预先准备好的对话

##### 12. **Start Sentence Array Sequence**
- **说明**：直接播放句子数组
- **输入**: Sentences 句子数组
- **使用场景**: 播放已处理的句子列表

##### 13. **Set Audio For Current Sentence** ⭐
- **说明**：为当前句子设置音频（核心节点）
- **输入**: 
  - Audio To Play: 音频文件
  - Volume Multiplier: 音量（0-1）
- **输出**: 成功/失败
- **使用场景**: 响应音频请求事件

##### 14. **Mark Current Sentence Complete**
- **说明**：手动标记当前句子完成
- **使用场景**: 自定义播放控制

##### 15. **Pause Sequence**
- **说明**：暂停播放
- **使用场景**: 用户点击暂停按钮

##### 16. **Resume Sequence**
- **说明**：恢复播放
- **使用场景**: 继续暂停的播放

##### 17. **Stop Sequence**
- **说明**：停止播放并清理状态
- **使用场景**: 结束或切换内容

##### 18. **Jump To Sentence**
- **说明**：跳转到指定句子
- **输入**: Index 句子索引（从0开始）
- **输出**: 成功/失败
- **使用场景**: 实现进度条拖动

##### 19. **Skip Current Sentence**
- **说明**：跳过当前句子
- **使用场景**: 快进功能

#### 三、流式输入类节点（9个）

##### 20. **Add Text To Queue** ⭐
- **说明**：添加单个文本片段到队列（流式核心）
- **输入**: 
  - Key: 键值（建议用递增数字）
  - Value: 文本内容
- **使用场景**: 接收AI流式回复

##### 21. **Add Text Map To Queue**
- **说明**：批量添加文本到队列
- **输入**: Text Map 文本映射
- **使用场景**: 批量添加多个片段

##### 22. **Add Text To Queue With Rules**
- **说明**：使用自定义规则添加文本
- **输入**: 
  - Key: 键值
  - Value: 文本
  - Rules: 处理规则

##### 23. **Add Text Map To Queue With Rules**
- **说明**：使用自定义规则批量添加
- **输入**: 
  - Text Map: 文本映射
  - Rules: 处理规则

##### 24. **Start Streaming Playback**
- **说明**：手动开始流式播放
- **使用场景**: 关闭自动播放时使用

##### 25. **Mark Stream Complete** ⭐
- **说明**：标记流式输入结束
- **使用场景**: AI回复完成时调用

##### 26. **Set Streaming Rules**
- **说明**：设置流式处理规则
- **输入**: Rules 规则结构体

##### 27. **Get Streaming Rules**
- **说明**：获取当前流式规则
- **输出**: Rules 规则结构体

##### 28. **Get Pending Queue Size**
- **说明**：获取待处理句子数量
- **输出**: 整数
- **使用场景**: 显示缓冲状态

#### 四、状态查询类节点（9个）

##### 29. **Get Progress**
- **说明**：获取播放进度
- **输出**: 
  - Current Index: 当前索引
  - Total Count: 总数
  - Progress Percent: 百分比(0-1)
- **使用场景**: 更新进度条

##### 30. **Get Current Sentence**
- **说明**：获取当前播放的句子
- **输出**: FSpeechSentence 结构体
- **使用场景**: 显示字幕

##### 31. **Get All Sentences**
- **说明**：获取所有句子列表
- **输出**: 句子数组
- **使用场景**: 显示完整文本

##### 32. **Get Current State**
- **说明**：获取播放器状态
- **输出**: ESpeechSequencerState 枚举
- **使用场景**: UI状态显示

##### 33. **Is Playing**
- **说明**：检查是否正在播放
- **输出**: 布尔值
- **使用场景**: 控制播放按钮状态

##### 34. **Is Streaming**
- **说明**：检查是否在流式模式
- **输出**: 布尔值

##### 35. **Is Waiting For More Input**
- **说明**：检查是否等待更多输入
- **输出**: 布尔值
- **使用场景**: 显示加载动画

##### 36. **Is Processing Async**
- **说明**：检查是否正在异步处理
- **输出**: 布尔值

##### 37. **Get Current Audio Duration**
- **说明**：获取当前音频时长
- **输出**: 浮点数（秒）

##### 38. **Get Async Queue Size**
- **说明**：获取异步任务队列大小
- **输出**: 整数

##### 39. **Reset From Error**
- **说明**：从错误状态恢复
- **使用场景**: 错误处理

## 🎯 事件系统（8个核心事件）

### 1. **OnSentenceStartAdvanced**
- **触发时机**: 句子开始播放
- **参数**: 
  - Sentence: 当前句子
  - Index: 句子索引
- **用途**: 显示字幕、高亮文本

### 2. **OnSentenceAudioRequestAdvanced** ⭐最重要
- **触发时机**: 需要音频时
- **参数**: 
  - Sentence: 需要音频的句子
  - Index: 句子索引
- **用途**: 调用TTS服务生成音频

### 3. **OnSentenceCompleteAdvanced**
- **触发时机**: 句子播放完成
- **参数**: 
  - Sentence: 完成的句子
  - Index: 句子索引
- **用途**: 更新进度、清理资源

### 4. **OnAllSentencesComplete**
- **触发时机**: 所有句子播放完成
- **参数**: 无
- **用途**: 播放结束处理

### 5. **OnProgressAdvanced**
- **触发时机**: 进度更新时
- **参数**: 
  - CurrentIndex: 当前索引
  - TotalCount: 总数
  - ProgressPercent: 百分比
- **用途**: 更新进度条UI

### 6. **OnSequenceError**
- **触发时机**: 发生错误时
- **参数**: ErrorMessage 错误信息
- **用途**: 显示错误提示

### 7. **OnStreamingStatusChanged**
- **触发时机**: 流式状态改变
- **参数**: 
  - bIsStreaming: 是否流式
  - PendingCount: 待处理数
- **用途**: 更新UI状态

### 8. **OnAsyncProcessingComplete**
- **触发时机**: 异步处理完成
- **参数**: ProcessedCount 处理数量
- **用途**: 日志记录

## 💡 流式输出详细教程

### 什么是流式输出？
就像ChatGPT回复时，文字是一点一点出现的，而不是一次性全部显示。流式输出让AI的回复能够实时转换成语音。

### 完整流式实现步骤：

#### 1. 初始化设置
```
Begin Play
    ↓
获取 SpeechSequencerManager
    ↓
保存为变量 (很重要！)
    ↓
绑定 OnSentenceAudioRequest 事件
```

#### 2. 接收AI回复
```
收到AI文本片段时：
    ↓
调用 Add Text To Queue
    ├─ Key: "1", "2", "3"... (递增数字)
    └─ Value: 收到的文本片段
```

#### 3. 处理音频请求（核心）
```
OnSentenceAudioRequest 事件触发：
    ↓
获取 Sentence.Text
    ↓
调用您的TTS服务 (如百度语音API)
    ↓
等待音频生成完成
    ↓
调用 Set Audio For Current Sentence
```

#### 4. 标记结束
```
AI回复完成时：
    ↓
调用 Mark Stream Complete
```

### 重要参数说明：
- **Min Sentences Before Start**: 积累几句才开始播放（默认2）
- **Auto Start Streaming**: 自动开始播放（建议开启）
- **Max Wait Time For Audio**: 音频生成超时时间（默认30秒）
- **Delay Between Sentences**: 句子之间的停顿时间（默认0.3秒）

## 🎨 实际案例

### 案例1：简单对话系统
```
1. 创建对话数据：
   Text Map:
   - "1" → "你好，欢迎来到我的商店。"
   - "2" → "今天有什么需要帮助的吗？"
   - "3" → "我们有很多优惠商品。"

2. 开始播放：
   调用 Start Text Sequence

3. 处理音频：
   在 OnSentenceAudioRequest 中：
   - 根据句子文本查找预录制音频
   - 或调用TTS服务生成
   - 设置音频
```

### 案例2：AI助手集成
```
1. 用户提问
2. 发送到AI (如ChatGPT API)
3. AI开始流式回复：
   片段1: Add Text To Queue("1", "根据我的分析")
   片段2: Add Text To Queue("2", "，答案是...")
   片段3: Add Text To Queue("3", "具体来说...")
4. 每个句子自动触发TTS
5. AI回复结束: Mark Stream Complete
```

## 🛠️ C++使用指南

### 基础设置
```cpp
// 包含头文件
#include "SpeechSequencerManager.h"
#include "SpeechSequencerBPLibrary.h"

// 创建管理器
ASpeechSequencerManager* Sequencer = GetWorld()->SpawnActor<ASpeechSequencerManager>();

// 绑定事件
Sequencer->OnSentenceAudioRequestAdvanced.AddDynamic(this, &AMyClass::HandleAudioRequest);
```

### 可用函数统计
- **文本处理函数**: 11个函数
- **播放控制函数**: 10个函数  
- **流式输入函数**: 7个函数
- **状态查询函数**: 10个函数
- **异步处理函数**: 2个函数

**总计**: 40+ C++可调用函数

## ⚙️ 数据结构说明

### FSpeechSentence 句子结构
```
- Text: 句子文本
- Duration: 音频时长  
- bProcessed: 是否已处理
- AudioPath: 音频路径
- SourceKey: 来源键值
```

### FTextProcessingRules 处理规则
```
- MinSentenceLength: 最小句子长度（默认3）
- MaxSentenceLength: 最大句子长度（默认150）
- bKeepPunctuation: 保留标点符号（默认true）
- bMergeShortSentences: 合并短句（默认true）
- ShortSentenceThreshold: 短句阈值（默认10）
- bSplitLongSentencesAtComma: 逗号分割长句（默认true）
- LongSentenceThreshold: 长句阈值（默认100）
```

### ESpeechSequencerState 状态枚举
```
- Idle: 空闲
- Playing: 播放中
- Paused: 已暂停
- WaitingForAudio: 等待音频
- WaitingForStream: 等待流输入
- Processing: 处理中
- Error: 错误状态
```

## ❓ 常见问题

### Q1: 为什么没有声音？
本插件不生成语音！您需要：
1. 使用TTS服务（百度、讯飞、Azure等）
2. 或准备预录制音频文件

### Q2: 如何接入TTS服务？
在 OnSentenceAudioRequest 事件中：
1. 获取句子文本
2. 调用TTS API（HTTP请求）
3. 等待音频返回
4. 调用 Set Audio For Current Sentence

### Q3: 文本顺序乱了？
使用递增数字作为键值："1", "2", "3"...

### Q4: 如何调整播放速度？
- Delay Between Sentences: 句子间隔（秒）
- Audio Duration Multiplier: 音频速度倍数

## 🚀 性能优化建议

1. **开启异步处理**：bEnableAsyncProcessing = true
2. **合理设置缓冲**：MinSentencesBeforeStart = 2-3
3. **及时清理**：使用完调用 Stop Sequence
4. **避免重复处理**：相同文本使用缓存

## 📞 技术支持

如有问题，请检查：
1. 是否正确绑定 OnSentenceAudioRequest 事件
2. 键值是否使用递增数字
3. TTS服务是否正常返回音频

---

**© 2024 odysseyzjh. All rights reserved.**

---

# SpeechSequencer Voice Sequence Plugin - English Manual

## 🌟 Plugin Introduction

SpeechSequencer is a professional Unreal Engine plugin designed for **speech sequence playback management**. It intelligently splits text into sentences and manages audio playback for each sentence in sequence.

**⚠️ Important: This plugin does NOT include speech synthesis!** You need to prepare audio files yourself or integrate third-party TTS services (like Google TTS, Azure, AWS Polly, etc.).

### Core Features
- 🎯 **Smart Text Processing**: Automatically splits long text into appropriate sentences
- 🚀 **Streaming Input Support**: Real-time text reception and processing (perfect for AI dialogues)
- 🎵 **Audio Management**: Complete control over sequential playback, pause, skip, etc.
- 🔧 **Performance Optimized**: Async processing, multi-threading support, smart caching

### Use Cases
- Game NPC dialogue systems
- AI voice assistant integration
- Audiobook players
- Educational software narration
- Real-time subtitle display

## 📚 Quick Start Guide

### Step 1: Setup
1. Install the plugin in your project's `Plugins` folder
2. Restart Unreal Engine and enable SpeechSequencer in Plugin Manager

### Step 2: Add Manager to Scene
1. Search for `SpeechSequencerManager` in Content Browser
2. Drag it into your level (position doesn't matter)
3. This is the core manager of the entire system

### Step 3: Create Basic Blueprint
```
Create New Blueprint → Choose Actor Class → Open Event Graph
```

### Step 4: Connect Core Events (Most Important!)
```
Begin Play
    ↓
Get SpeechSequencerManager Reference
    ↓
Bind Event: On Sentence Audio Request Advanced
    ↓
In the event:
    ├─ Get sentence text (Sentence.Text)
    ├─ Call your TTS service to generate audio
    └─ Call Set Audio For Current Sentence
```

## 🎮 Blueprint Usage Details

### 📊 Node Overview

**Total 39 Blueprint nodes, categorized as follows:**

1. **Text Processing** (10 nodes)
2. **Playback Control** (9 nodes)
3. **Streaming Input** (9 nodes)
4. **Status Query** (9 nodes)
5. **Configuration** (2 nodes)

### 📋 Complete Node List

#### 1. Text Processing Nodes (10)

##### 1. **Process Text To Sentences (Advanced)**
- **Description**: Intelligently converts text map to sentence array with advanced splitting rules
- **Input**:
  - Text Map: Key-value text pairs (e.g. "1"→"First paragraph")
  - Rules: Processing rules
- **Output**: Sentence array
- **Use Case**: Process complete dialogues or articles

##### 2. **Split Text To Sentences**
- **Description**: Split a single long text into sentence array
- **Input**: 
  - Text: Text to split
  - Rules: Processing rules
- **Output**: String array
- **Use Case**: Process single paragraph

##### 3. **Clean Text**
- **Description**: Clean extra spaces, HTML tags, repeated punctuation from text
- **Input**: Raw text
- **Output**: Cleaned text
- **Use Case**: Preprocess web or user input

##### 4. **Smart Split Sentences (Enhanced)**
- **Description**: Smart sentence splitting considering quotes, parentheses, abbreviations
- **Input**: 
  - Text: Text
  - Rules: Splitting rules
- **Output**: Sentence array
- **Use Case**: When precise splitting needed

##### 5. **Detect Text Language**
- **Description**: Detect if text is Chinese (over 30% Chinese characters)
- **Input**: Text
- **Output**: Boolean
- **Use Case**: Multi-language processing

##### 6. **Validate Sentence**
- **Description**: Validate if sentence meets playback requirements
- **Input**: 
  - Sentence: Sentence
  - Rules: Validation rules
- **Output**: Boolean
- **Use Case**: Filter too short sentences

##### 7. **Process Special Format Text**
- **Description**: Process special formats like numbered lists
- **Input**: Text
- **Output**: Sentence array
- **Use Case**: Process "1. xxx 2. xxx" format

##### 8. **Clear Text Cache**
- **Description**: Clear text processing cache
- **Use Case**: Release memory

##### 9. **Get Cache Size**
- **Description**: Get current cache size
- **Output**: Integer
- **Use Case**: Performance monitoring

##### 10. **Generate New UUID**
- **Description**: Generate unique identifier
- **Output**: UUID string
- **Use Case**: Generate unique keys for text fragments

#### 2. Playback Control Nodes (9)

##### 11. **Start Text Sequence**
- **Description**: Start playing complete text sequence (non-streaming)
- **Input**: 
  - Text Map: Text mapping
  - Rules: Processing rules
- **Use Case**: Play pre-prepared dialogues

##### 12. **Start Sentence Array Sequence**
- **Description**: Directly play sentence array
- **Input**: Sentences array
- **Use Case**: Play processed sentence list

##### 13. **Set Audio For Current Sentence** ⭐
- **Description**: Set audio for current sentence (Core node)
- **Input**: 
  - Audio To Play: Audio file
  - Volume Multiplier: Volume (0-1)
- **Output**: Success/Failure
- **Use Case**: Respond to audio request event

##### 14. **Mark Current Sentence Complete**
- **Description**: Manually mark current sentence as complete
- **Use Case**: Custom playback control

##### 15. **Pause Sequence**
- **Description**: Pause playback
- **Use Case**: User clicks pause button

##### 16. **Resume Sequence**
- **Description**: Resume playback
- **Use Case**: Continue paused playback

##### 17. **Stop Sequence**
- **Description**: Stop playback and clear states
- **Use Case**: End or switch content

##### 18. **Jump To Sentence**
- **Description**: Jump to specific sentence
- **Input**: Index (starts from 0)
- **Output**: Success/Failure
- **Use Case**: Implement progress bar dragging

##### 19. **Skip Current Sentence**
- **Description**: Skip current sentence
- **Use Case**: Fast forward feature

#### 3. Streaming Input Nodes (9)

##### 20. **Add Text To Queue** ⭐
- **Description**: Add single text fragment to queue (Streaming core)
- **Input**: 
  - Key: Key value (use incremental numbers)
  - Value: Text content
- **Use Case**: Receive AI streaming responses

##### 21. **Add Text Map To Queue**
- **Description**: Add text map to queue in batch
- **Input**: Text Map
- **Use Case**: Add multiple fragments

##### 22. **Add Text To Queue With Rules**
- **Description**: Add text with custom rules
- **Input**: 
  - Key: Key
  - Value: Text
  - Rules: Processing rules

##### 23. **Add Text Map To Queue With Rules**
- **Description**: Batch add with custom rules
- **Input**: 
  - Text Map: Text mapping
  - Rules: Processing rules

##### 24. **Start Streaming Playback**
- **Description**: Manually start streaming playback
- **Use Case**: Use when auto-play is disabled

##### 25. **Mark Stream Complete** ⭐
- **Description**: Mark streaming input as complete
- **Use Case**: Call when AI response completes

##### 26. **Set Streaming Rules**
- **Description**: Set streaming processing rules
- **Input**: Rules struct

##### 27. **Get Streaming Rules**
- **Description**: Get current streaming rules
- **Output**: Rules struct

##### 28. **Get Pending Queue Size**
- **Description**: Get pending sentence count
- **Output**: Integer
- **Use Case**: Display buffer status

#### 4. Status Query Nodes (9)

##### 29. **Get Progress**
- **Description**: Get playback progress
- **Output**: 
  - Current Index: Current index
  - Total Count: Total count
  - Progress Percent: Percentage (0-1)
- **Use Case**: Update progress bar

##### 30. **Get Current Sentence**
- **Description**: Get currently playing sentence
- **Output**: FSpeechSentence struct
- **Use Case**: Display subtitles

##### 31. **Get All Sentences**
- **Description**: Get all sentences list
- **Output**: Sentence array
- **Use Case**: Display full text

##### 32. **Get Current State**
- **Description**: Get player state
- **Output**: ESpeechSequencerState enum
- **Use Case**: UI state display

##### 33. **Is Playing**
- **Description**: Check if playing
- **Output**: Boolean
- **Use Case**: Control play button state

##### 34. **Is Streaming**
- **Description**: Check if in streaming mode
- **Output**: Boolean

##### 35. **Is Waiting For More Input**
- **Description**: Check if waiting for more input
- **Output**: Boolean
- **Use Case**: Show loading animation

##### 36. **Is Processing Async**
- **Description**: Check if processing asynchronously
- **Output**: Boolean

##### 37. **Get Current Audio Duration**
- **Description**: Get current audio duration
- **Output**: Float (seconds)

##### 38. **Get Async Queue Size**
- **Description**: Get async task queue size
- **Output**: Integer

##### 39. **Reset From Error**
- **Description**: Reset from error state
- **Use Case**: Error handling

## 🎯 Event System (8 Core Events)

### 1. **OnSentenceStartAdvanced**
- **Trigger**: Sentence starts playing
- **Parameters**: 
  - Sentence: Current sentence
  - Index: Sentence index
- **Usage**: Display subtitles, highlight text

### 2. **OnSentenceAudioRequestAdvanced** ⭐Most Important
- **Trigger**: When audio needed
- **Parameters**: 
  - Sentence: Sentence needing audio
  - Index: Sentence index
- **Usage**: Call TTS service to generate audio

### 3. **OnSentenceCompleteAdvanced**
- **Trigger**: Sentence playback complete
- **Parameters**: 
  - Sentence: Completed sentence
  - Index: Sentence index
- **Usage**: Update progress, cleanup resources

### 4. **OnAllSentencesComplete**
- **Trigger**: All sentences complete
- **Parameters**: None
- **Usage**: Handle playback end

### 5. **OnProgressAdvanced**
- **Trigger**: Progress updates
- **Parameters**: 
  - CurrentIndex: Current index
  - TotalCount: Total count
  - ProgressPercent: Percentage
- **Usage**: Update progress bar UI

### 6. **OnSequenceError**
- **Trigger**: When error occurs
- **Parameters**: ErrorMessage
- **Usage**: Display error message

### 7. **OnStreamingStatusChanged**
- **Trigger**: Streaming status changes
- **Parameters**: 
  - bIsStreaming: Is streaming
  - PendingCount: Pending count
- **Usage**: Update UI state

### 8. **OnAsyncProcessingComplete**
- **Trigger**: Async processing complete
- **Parameters**: ProcessedCount
- **Usage**: Logging

## 💡 Streaming Output Tutorial

### What is Streaming Output?
Like ChatGPT responses, text appears gradually rather than all at once. Streaming output allows AI responses to be converted to speech in real-time.

### Complete Streaming Implementation:

#### 1. Initialize Setup
```
Begin Play
    ↓
Get SpeechSequencerManager
    ↓
Save as Variable (Important!)
    ↓
Bind OnSentenceAudioRequest Event
```

#### 2. Receive AI Response
```
When AI text fragment arrives:
    ↓
Call Add Text To Queue
    ├─ Key: "1", "2", "3"... (incremental numbers)
    └─ Value: Received text fragment
```

#### 3. Handle Audio Request (Core)
```
OnSentenceAudioRequest Event Triggered:
    ↓
Get Sentence.Text
    ↓
Call Your TTS Service (e.g., Google TTS API)
    ↓
Wait for Audio Generation
    ↓
Call Set Audio For Current Sentence
```

#### 4. Mark Completion
```
When AI Response Complete:
    ↓
Call Mark Stream Complete
```

### Important Parameters:
- **Min Sentences Before Start**: Buffer sentences before playback (default 2)
- **Auto Start Streaming**: Auto-start playback (recommended ON)
- **Max Wait Time For Audio**: Audio generation timeout (default 30s)
- **Delay Between Sentences**: Pause between sentences (default 0.3s)

## 🎨 Practical Examples

### Example 1: Simple Dialogue System
```
1. Create Dialogue Data:
   Text Map:
   - "1" → "Hello, welcome to my shop."
   - "2" → "How can I help you today?"
   - "3" → "We have many items on sale."

2. Start Playback:
   Call Start Text Sequence

3. Handle Audio:
   In OnSentenceAudioRequest:
   - Find pre-recorded audio by sentence text
   - Or call TTS service to generate
   - Set audio
```

### Example 2: AI Assistant Integration
```
1. User asks question
2. Send to AI (e.g., ChatGPT API)
3. AI starts streaming response:
   Fragment 1: Add Text To Queue("1", "Based on my analysis")
   Fragment 2: Add Text To Queue("2", ", the answer is...")
   Fragment 3: Add Text To Queue("3", "Specifically...")
4. Each sentence auto-triggers TTS
5. AI response ends: Mark Stream Complete
```

## 🛠️ C++ Usage Guide

### Basic Setup
```cpp
// Include headers
#include "SpeechSequencerManager.h"
#include "SpeechSequencerBPLibrary.h"

// Create manager
ASpeechSequencerManager* Sequencer = GetWorld()->SpawnActor<ASpeechSequencerManager>();

// Bind events
Sequencer->OnSentenceAudioRequestAdvanced.AddDynamic(this, &AMyClass::HandleAudioRequest);
```

### Available Functions
- **Text Processing**: 11 functions
- **Playback Control**: 10 functions  
- **Streaming Input**: 7 functions
- **Status Query**: 10 functions
- **Async Processing**: 2 functions

**Total**: 40+ C++ callable functions

## ⚙️ Data Structures

### FSpeechSentence Structure
```
- Text: Sentence text
- Duration: Audio duration  
- bProcessed: Is processed
- AudioPath: Audio path
- SourceKey: Source key
```

### FTextProcessingRules Structure
```
- MinSentenceLength: Min sentence length (default 3)
- MaxSentenceLength: Max sentence length (default 150)
- bKeepPunctuation: Keep punctuation (default true)
- bMergeShortSentences: Merge short sentences (default true)
- ShortSentenceThreshold: Short sentence threshold (default 10)
- bSplitLongSentencesAtComma: Split at comma (default true)
- LongSentenceThreshold: Long sentence threshold (default 100)
```

### ESpeechSequencerState Enum
```
- Idle: Idle
- Playing: Playing
- Paused: Paused
- WaitingForAudio: Waiting for audio
- WaitingForStream: Waiting for stream
- Processing: Processing
- Error: Error state
```

## ❓ FAQ

### Q1: Why no sound?
This plugin doesn't generate speech! You need to:
1. Use TTS services (Google, Azure, AWS, etc.)
2. Or prepare pre-recorded audio files

### Q2: How to integrate TTS?
In OnSentenceAudioRequest event:
1. Get sentence text
2. Call TTS API (HTTP request)
3. Wait for audio response
4. Call Set Audio For Current Sentence

### Q3: Text order is wrong?
Use incremental numbers as keys: "1", "2", "3"...

### Q4: How to adjust playback speed?
- Delay Between Sentences: Pause between sentences (seconds)
- Audio Duration Multiplier: Audio speed multiplier

## 🚀 Performance Tips

1. **Enable Async**: bEnableAsyncProcessing = true
2. **Buffer Settings**: MinSentencesBeforeStart = 2-3
3. **Cleanup**: Call Stop Sequence when done
4. **Avoid Reprocessing**: Use cache for same text

## 📞 Technical Support

For issues, please check:
1. OnSentenceAudioRequest event properly bound
2. Keys using incremental numbers
3. TTS service returning audio properly

---

**© 2024 odysseyzjh. All rights reserved.**