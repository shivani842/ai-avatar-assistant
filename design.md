# Design Document: AI Interactive Avatar Assistant

## Overview

The AI Interactive Avatar Assistant is a real-time conversational system that combines speech recognition, natural language processing, text-to-speech synthesis, and 3D avatar animation to create engaging human-like interactions. The system is architected as a client-server application with two primary interfaces: a User Interface for end-user conversations and an Admin Panel for system configuration.

The design emphasizes low-latency responses, natural conversational flow, and modular architecture to support different deployment scenarios (educational, customer service, general assistance). The system processes multi-modal input (voice and text), maintains conversation context, and generates synchronized audio-visual responses through an animated avatar.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        UI[User Interface]
        AP[Admin Panel]
    end
    
    subgraph "API Gateway"
        GW[API Gateway / Load Balancer]
    end
    
    subgraph "Application Layer"
        CS[Conversation Service]
        AS[Admin Service]
        AUTH[Authentication Service]
    end
    
    subgraph "Processing Layer"
        STT[Speech-to-Text Service]
        NLP[NLP Engine]
        TTS[Text-to-Speech Service]
        ANIM[Animation Controller]
    end
    
    subgraph "Data Layer"
        KB[Knowledge Base]
        CS_DB[Conversation Store]
        CONFIG[Configuration Store]
        CACHE[Response Cache]
    end
    
    UI -->|WebSocket| GW
    AP -->|HTTPS| GW
    GW --> CS
    GW --> AS
    AS --> AUTH
    CS --> STT
    CS --> NLP
    CS --> TTS
    CS --> ANIM
    NLP --> KB
    NLP --> CACHE
    CS --> CS_DB
    AS --> CONFIG
    AS --> KB
```

### Component Interaction Flow

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant CS as Conversation Service
    participant STT as Speech-to-Text
    participant NLP as NLP Engine
    participant KB as Knowledge Base
    participant TTS as Text-to-Speech
    participant ANIM as Animation Controller
    
    User->>UI: Speaks/Types input
    UI->>CS: Send input (audio/text)
    
    alt Voice Input
        CS->>STT: Convert audio to text
        STT-->>CS: Transcribed text
    end
    
    CS->>NLP: Process text + context
    NLP->>KB: Query knowledge base
    KB-->>NLP: Relevant information
    NLP-->>CS: Generated response
    
    par Parallel Processing
        CS->>TTS: Generate speech
        TTS-->>CS: Audio stream
    and
        CS->>ANIM: Generate animation data
        ANIM-->>CS: Animation keyframes
    end
    
    CS->>UI: Stream response (audio + animation)
    UI->>User: Display avatar + play audio
```

## Components and Interfaces

### 1. User Interface Module

**Responsibilities:**
- Capture user voice input via microphone
- Provide text input interface
- Render 3D avatar with animations
- Play synthesized speech audio
- Display conversation history and captions
- Manage WebSocket connection for real-time communication

**Key Interfaces:**

```typescript
interface UserInterfaceController {
  // Input handling
  startVoiceCapture(): Promise<void>
  stopVoiceCapture(): Promise<AudioBlob>
  submitTextInput(text: string): Promise<void>
  
  // Output rendering
  renderAvatarFrame(animationData: AnimationFrame): void
  playAudioStream(audioStream: AudioStream): void
  displayCaption(text: string): void
  
  // Session management
  initializeSession(): Promise<SessionId>
  endSession(): Promise<void>
  
  // Mode switching
  switchInputMode(mode: 'voice' | 'text'): void
}

interface AvatarRenderer {
  loadAvatarModel(modelId: string): Promise<void>
  applyAnimation(keyframes: AnimationKeyframe[]): void
  syncLipMovement(phonemes: Phoneme[], timestamps: number[]): void
  applyFacialExpression(expression: Expression): void
  renderFrame(): void
}
```

### 2. Admin Panel Module

**Responsibilities:**
- Authenticate administrators
- Manage knowledge base content
- Configure avatar personality and behavior
- Define and manage conversation topics
- Monitor system usage and performance

**Key Interfaces:**

```typescript
interface AdminPanelController {
  // Authentication
  login(credentials: Credentials): Promise<AuthToken>
  logout(): Promise<void>
  validateSession(token: AuthToken): Promise<boolean>
  
  // Knowledge base management
  getKnowledgeBase(): Promise<KnowledgeBase>
  addKnowledgeEntry(entry: KnowledgeEntry): Promise<void>
  updateKnowledgeEntry(id: string, entry: KnowledgeEntry): Promise<void>
  deleteKnowledgeEntry(id: string): Promise<void>
  organizeByTopic(entries: string[], topic: string): Promise<void>
  
  // Avatar configuration
  getAvatarConfig(): Promise<AvatarConfig>
  updateAvatarPersonality(personality: PersonalitySettings): Promise<void>
  updateResponseStyle(style: ResponseStyle): Promise<void>
  
  // Topic management
  createTopic(topic: Topic): Promise<void>
  updateTopic(id: string, topic: Topic): Promise<void>
  toggleTopicStatus(id: string, enabled: boolean): Promise<void>
}
```

### 3. Conversation Service

**Responsibilities:**
- Orchestrate the conversation flow
- Maintain conversation context and history
- Coordinate between STT, NLP, TTS, and Animation services
- Manage WebSocket connections
- Handle session lifecycle

**Key Interfaces:**

```typescript
interface ConversationService {
  // Session management
  createSession(userId: string): Promise<Session>
  getSession(sessionId: string): Promise<Session>
  endSession(sessionId: string): Promise<void>
  
  // Input processing
  processVoiceInput(sessionId: string, audio: AudioBlob): Promise<Response>
  processTextInput(sessionId: string, text: string): Promise<Response>
  
  // Context management
  getConversationContext(sessionId: string): Promise<ConversationContext>
  updateContext(sessionId: string, context: ConversationContext): Promise<void>
  
  // Interruption handling
  interruptResponse(sessionId: string): Promise<void>
}

interface Session {
  id: string
  userId: string
  startTime: Date
  lastActivityTime: Date
  context: ConversationContext
  history: ConversationTurn[]
}

interface ConversationContext {
  currentTopic: string
  mentionedEntities: Map<string, Entity>
  userPreferences: UserPreferences
  conversationGoal?: string
}
```

### 4. Speech-to-Text Service

**Responsibilities:**
- Convert audio input to text transcription
- Filter background noise
- Detect speech boundaries (start/end)
- Handle multiple audio formats

**Key Interfaces:**

```typescript
interface SpeechToTextService {
  transcribe(audio: AudioBlob): Promise<TranscriptionResult>
  transcribeStream(audioStream: AudioStream): AsyncIterator<PartialTranscription>
  detectSpeechEnd(audioStream: AudioStream): Promise<boolean>
}

interface TranscriptionResult {
  text: string
  confidence: number
  language: string
  duration: number
}
```

### 5. NLP Engine

**Responsibilities:**
- Analyze user intent from text input
- Query knowledge base for relevant information
- Generate contextually appropriate responses
- Apply personality and style settings
- Maintain conversation coherence

**Key Interfaces:**

```typescript
interface NLPEngine {
  // Intent analysis
  analyzeIntent(text: string, context: ConversationContext): Promise<Intent>
  
  // Response generation
  generateResponse(
    intent: Intent,
    context: ConversationContext,
    config: AvatarConfig
  ): Promise<GeneratedResponse>
  
  // Knowledge retrieval
  queryKnowledge(query: string, topic?: string): Promise<KnowledgeResult[]>
  
  // Clarification
  needsClarification(intent: Intent): boolean
  generateClarificationQuestion(intent: Intent): string
}

interface Intent {
  type: IntentType  // question, statement, command, greeting, etc.
  topic: string
  entities: Entity[]
  sentiment: Sentiment
  confidence: number
}

interface GeneratedResponse {
  text: string
  emotion: Emotion
  citations: string[]
  suggestedFollowUps: string[]
}
```

### 6. Text-to-Speech Service

**Responsibilities:**
- Convert text responses to natural speech audio
- Apply prosody and pacing
- Generate phoneme timing for lip-sync
- Support multiple voices and languages

**Key Interfaces:**

```typescript
interface TextToSpeechService {
  synthesize(text: string, config: VoiceConfig): Promise<SpeechResult>
  synthesizeStream(text: string, config: VoiceConfig): AsyncIterator<AudioChunk>
  getPhonemeTimings(text: string): Promise<PhonemeTimeline>
}

interface SpeechResult {
  audio: AudioBlob
  phonemes: PhonemeTimeline
  duration: number
}

interface PhonemeTimeline {
  phonemes: Phoneme[]
  timestamps: number[]  // milliseconds from start
}

interface VoiceConfig {
  voiceId: string
  rate: number  // 0.5 to 2.0
  pitch: number  // 0.5 to 2.0
  volume: number  // 0.0 to 1.0
}
```

### 7. Animation Controller

**Responsibilities:**
- Generate facial animation keyframes
- Synchronize lip movements with phonemes
- Apply emotional expressions
- Generate idle animations (breathing, blinking)

**Key Interfaces:**

```typescript
interface AnimationController {
  generateLipSync(phonemes: PhonemeTimeline): Promise<AnimationKeyframe[]>
  applyEmotion(emotion: Emotion, intensity: number): Promise<FacialExpression>
  generateIdleAnimation(duration: number): Promise<AnimationKeyframe[]>
  blendAnimations(animations: Animation[], weights: number[]): Animation
}

interface AnimationKeyframe {
  timestamp: number  // milliseconds
  blendshapes: Map<string, number>  // blendshape name -> weight (0-1)
}

interface FacialExpression {
  blendshapes: Map<string, number>
  duration: number
}

type Emotion = 'neutral' | 'happy' | 'sad' | 'surprised' | 'thoughtful' | 'concerned'
```

### 8. Knowledge Base

**Responsibilities:**
- Store and index information content
- Support semantic search
- Organize content by topics
- Version control for content updates

**Key Interfaces:**

```typescript
interface KnowledgeBase {
  // Content management
  addEntry(entry: KnowledgeEntry): Promise<string>
  updateEntry(id: string, entry: KnowledgeEntry): Promise<void>
  deleteEntry(id: string): Promise<void>
  getEntry(id: string): Promise<KnowledgeEntry>
  
  // Search and retrieval
  search(query: string, options: SearchOptions): Promise<KnowledgeResult[]>
  searchByTopic(topic: string): Promise<KnowledgeEntry[]>
  
  // Topic management
  getTopics(): Promise<Topic[]>
  getEntriesByTopic(topicId: string): Promise<KnowledgeEntry[]>
}

interface KnowledgeEntry {
  id: string
  title: string
  content: string
  topics: string[]
  metadata: Map<string, any>
  createdAt: Date
  updatedAt: Date
}

interface SearchOptions {
  maxResults: number
  minRelevance: number
  topics?: string[]
}
```

### 9. Authentication Service

**Responsibilities:**
- Authenticate administrators
- Manage sessions and tokens
- Enforce authorization policies

**Key Interfaces:**

```typescript
interface AuthenticationService {
  authenticate(credentials: Credentials): Promise<AuthResult>
  validateToken(token: AuthToken): Promise<ValidationResult>
  refreshToken(token: AuthToken): Promise<AuthToken>
  revokeToken(token: AuthToken): Promise<void>
  
  // Session management
  createSession(userId: string): Promise<SessionToken>
  validateSession(token: SessionToken): Promise<boolean>
  endSession(token: SessionToken): Promise<void>
}

interface AuthResult {
  success: boolean
  token?: AuthToken
  expiresAt?: Date
  error?: string
}
```

## Data Models

### Core Data Structures

```typescript
// Conversation data
interface ConversationTurn {
  id: string
  sessionId: string
  timestamp: Date
  userInput: {
    type: 'voice' | 'text'
    content: string
    audioUrl?: string
  }
  avatarResponse: {
    text: string
    audioUrl: string
    emotion: Emotion
    duration: number
  }
}

// Configuration data
interface AvatarConfig {
  personality: PersonalitySettings
  responseStyle: ResponseStyle
  voiceConfig: VoiceConfig
  animationPreferences: AnimationPreferences
}

interface PersonalitySettings {
  formality: number  // 0 (casual) to 1 (formal)
  enthusiasm: number  // 0 (reserved) to 1 (energetic)
  verbosity: number  // 0 (concise) to 1 (detailed)
  empathy: number  // 0 (neutral) to 1 (empathetic)
}

interface ResponseStyle {
  tone: 'professional' | 'friendly' | 'educational' | 'supportive'
  maxResponseLength: number  // words
  useHumor: boolean
  citeSources: boolean
}

// Topic management
interface Topic {
  id: string
  name: string
  description: string
  enabled: boolean
  boundaries: string[]  // descriptions of what's in/out of scope
  relatedTopics: string[]
}

// Animation data
interface Animation {
  keyframes: AnimationKeyframe[]
  duration: number
  loop: boolean
}

interface Phoneme {
  symbol: string  // IPA or ARPABET
  duration: number  // milliseconds
}

// User preferences
interface UserPreferences {
  inputMode: 'voice' | 'text' | 'both'
  captionsEnabled: boolean
  speechRate: number
  volume: number
  avatarModel: string
}
```

### Database Schema

**Conversations Table:**
- session_id (PK)
- user_id
- start_time
- end_time
- context (JSON)
- status

**Conversation_Turns Table:**
- turn_id (PK)
- session_id (FK)
- timestamp
- user_input (JSON)
- avatar_response (JSON)

**Knowledge_Entries Table:**
- entry_id (PK)
- title
- content (TEXT)
- topics (JSON array)
- metadata (JSON)
- created_at
- updated_at
- version

**Topics Table:**
- topic_id (PK)
- name
- description
- enabled (BOOLEAN)
- boundaries (JSON array)
- related_topics (JSON array)

**Avatar_Configs Table:**
- config_id (PK)
- personality_settings (JSON)
- response_style (JSON)
- voice_config (JSON)
- animation_preferences (JSON)
- updated_at

**Admin_Users Table:**
- user_id (PK)
- username
- password_hash
- role
- created_at
- last_login

**Sessions Table:**
- session_token (PK)
- user_id (FK)
- created_at
- expires_at
- last_activity

## Real-Time Voice Conversation Workflow

### Overview

The real-time voice conversation workflow is the core interaction pattern that enables natural, low-latency voice-based communication between users and the AI avatar. This workflow leverages WebRTC for real-time audio streaming and WebSocket for bidirectional communication.

### Real-Time Communication Architecture with LiveKit

**LiveKit Integration:**

LiveKit is used as the real-time communication infrastructure to handle:
- Low-latency audio streaming (WebRTC)
- Automatic network adaptation and quality adjustment
- Echo cancellation and noise suppression
- Multi-party room management (for future group features)
- Recording and playback capabilities

```mermaid
graph TB
    subgraph "Client Side"
        MIC[Microphone]
        SPEAKER[Speaker]
        AVATAR[Avatar Renderer]
        LK_CLIENT[LiveKit Client SDK]
    end
    
    subgraph "LiveKit Cloud/Server"
        LK_ROOM[LiveKit Room]
        LK_SFU[Selective Forwarding Unit]
    end
    
    subgraph "Backend Services"
        CONV[Conversation Service]
        STT[Speech-to-Text]
        NLP[NLP Engine]
        TTS[Text-to-Speech]
        ANIM[Animation Controller]
    end
    
    MIC -->|Audio Stream| LK_CLIENT
    LK_CLIENT -->|WebRTC| LK_SFU
    LK_SFU --> LK_ROOM
    LK_ROOM -->|Audio Track| CONV
    CONV --> STT
    STT --> NLP
    NLP --> TTS
    TTS -->|Audio Stream| LK_ROOM
    LK_ROOM -->|WebRTC| LK_SFU
    LK_SFU --> LK_CLIENT
    LK_CLIENT --> SPEAKER
    
    NLP --> ANIM
    ANIM -->|WebSocket| AVATAR
```

### Voice Conversation Flow

**Step-by-Step Workflow:**

1. **Session Initialization**
   - User opens the application
   - Client establishes WebSocket connection to backend
   - Backend creates conversation session and LiveKit room
   - Client joins LiveKit room with audio track enabled
   - Avatar initializes in idle state

2. **Voice Input Capture**
   - User speaks into microphone
   - LiveKit Client SDK captures audio with automatic gain control
   - Audio is streamed via WebRTC to LiveKit SFU
   - LiveKit applies echo cancellation and noise suppression
   - Audio track is forwarded to Conversation Service

3. **Speech-to-Text Processing**
   - Conversation Service receives audio chunks in real-time
   - Audio is buffered and sent to Speech-to-Text Service
   - STT performs streaming transcription
   - Partial transcriptions are sent back for immediate feedback
   - Voice Activity Detection (VAD) identifies speech boundaries
   - When silence is detected (>3s), final transcription is produced

4. **Intent Analysis and Response Generation**
   - Final transcription is sent to NLP Engine with conversation context
   - NLP analyzes intent and queries Knowledge Base
   - Response is generated with emotion metadata
   - Response text is sent to both TTS and Animation Controller

5. **Parallel Audio and Animation Generation**
   - **Audio Path:**
     - TTS synthesizes speech with phoneme timings
     - Audio is streamed back through LiveKit room
     - Client receives audio via WebRTC and plays through speakers
   
   - **Animation Path:**
     - Animation Controller generates lip-sync keyframes from phonemes
     - Emotion-based facial expressions are applied
     - Animation data is sent via WebSocket to client
     - Avatar Renderer applies animations synchronized with audio

6. **Real-Time Synchronization**
   - Audio playback timestamp is used as master clock
   - Animation keyframes are applied based on audio timestamp
   - Lip movements sync with phonemes within 50ms tolerance
   - Facial expressions transition smoothly during speech

7. **Interruption Handling**
   - If user speaks during avatar response:
     - VAD detects new speech input
     - Current TTS audio is immediately stopped
     - Animation transitions to listening state
     - New user input is processed
   - If user focuses text input:
     - Audio playback is paused
     - Animation transitions to idle state

8. **Continuous Conversation**
   - Conversation context is maintained throughout session
   - Each turn is stored in conversation history
   - Context is used for reference resolution in subsequent turns
   - Session remains active until user closes or 30min timeout

### LiveKit Configuration

**Room Settings:**
```typescript
interface LiveKitRoomConfig {
  name: string  // session_id
  emptyTimeout: number  // 30 minutes
  maxParticipants: number  // 2 (user + AI avatar)
  audioCodec: 'opus'  // Low latency, high quality
  audioBitrate: 64000  // 64 kbps for voice
}
```

**Audio Track Settings:**
```typescript
interface AudioTrackConfig {
  echoCancellation: true
  noiseSuppression: true
  autoGainControl: true
  sampleRate: 16000  // 16kHz for speech
  channelCount: 1  // Mono
}
```

**Client SDK Integration:**
```typescript
interface LiveKitClientController {
  // Room management
  connectToRoom(token: string, roomName: string): Promise<Room>
  disconnectFromRoom(): Promise<void>
  
  // Audio publishing
  publishMicrophone(): Promise<LocalAudioTrack>
  unpublishMicrophone(): Promise<void>
  
  // Audio subscription
  subscribeToAudioTrack(track: RemoteAudioTrack): void
  unsubscribeFromAudioTrack(track: RemoteAudioTrack): void
  
  // Events
  onTrackSubscribed(callback: (track: RemoteTrack) => void): void
  onTrackUnsubscribed(callback: (track: RemoteTrack) => void): void
  onDisconnected(callback: () => void): void
}
```

### Latency Optimization

**Target Latencies:**
- Microphone to STT: <100ms (LiveKit WebRTC)
- STT processing: <500ms (streaming transcription)
- NLP processing: <1000ms (intent + response generation)
- TTS synthesis: <500ms (streaming synthesis)
- Audio playback: <100ms (LiveKit WebRTC)
- **Total end-to-end: <2200ms**

**Optimization Strategies:**
- Use streaming STT for partial results
- Implement response caching for common queries
- Pre-generate TTS for frequent responses
- Use WebRTC for minimal audio latency
- Parallel processing of TTS and animation generation
- Client-side audio buffering for smooth playback

## Avatar Animation System Design

### Overview

The avatar animation system creates lifelike facial animations synchronized with speech and emotional expressions. The system uses blend shape-based facial animation with real-time rendering in the browser using Three.js and WebGL.

### Animation Architecture

```mermaid
graph TB
    subgraph "Animation Pipeline"
        PHONEMES[Phoneme Timeline]
        EMOTION[Emotion Metadata]
        IDLE[Idle State]
        
        LIPSYNC[Lip-Sync Generator]
        EXPRESSION[Expression Generator]
        IDLE_GEN[Idle Animation Generator]
        
        BLENDER[Animation Blender]
        KEYFRAMES[Final Keyframes]
    end
    
    subgraph "Rendering"
        AVATAR_MODEL[3D Avatar Model]
        BLENDSHAPES[Blend Shapes]
        RENDERER[Three.js Renderer]
        CANVAS[WebGL Canvas]
    end
    
    PHONEMES --> LIPSYNC
    EMOTION --> EXPRESSION
    IDLE --> IDLE_GEN
    
    LIPSYNC --> BLENDER
    EXPRESSION --> BLENDER
    IDLE_GEN --> BLENDER
    
    BLENDER --> KEYFRAMES
    KEYFRAMES --> BLENDSHAPES
    AVATAR_MODEL --> RENDERER
    BLENDSHAPES --> RENDERER
    RENDERER --> CANVAS
```

### Blend Shape System

**Core Blend Shapes (ARKit Compatible):**

*Mouth/Lip Shapes (Visemes):*
- mouthClose
- mouthFunnel (oo sound)
- mouthPucker (u sound)
- mouthOpen (ah sound)
- mouthSmile
- mouthFrown
- jawOpen
- jawForward
- jawLeft / jawRight

*Eye Shapes:*
- eyeBlinkLeft / eyeBlinkRight
- eyeWideLeft / eyeWideRight
- eyeSquintLeft / eyeSquintRight
- eyeLookUpLeft / eyeLookUpRight
- eyeLookDownLeft / eyeLookDownRight

*Eyebrow Shapes:*
- browDownLeft / browDownRight
- browInnerUp
- browOuterUpLeft / browOuterUpRight

*Cheek Shapes:*
- cheekPuff
- cheekSquintLeft / cheekSquintRight

**Blend Shape Weights:**
- Each blend shape has a weight value from 0.0 (no effect) to 1.0 (full effect)
- Multiple blend shapes can be active simultaneously
- Weights are interpolated smoothly between keyframes

### Lip-Sync Animation

**Phoneme to Viseme Mapping:**

```typescript
const PHONEME_TO_VISEME_MAP: Map<string, BlendShapeWeights> = {
  // Vowels
  'AA': { mouthOpen: 0.8, jawOpen: 0.6 },  // "father"
  'AE': { mouthOpen: 0.6, mouthSmile: 0.3 },  // "cat"
  'AH': { mouthOpen: 0.5, jawOpen: 0.4 },  // "but"
  'AO': { mouthFunnel: 0.7, jawOpen: 0.5 },  // "dog"
  'EH': { mouthOpen: 0.4, mouthSmile: 0.2 },  // "bed"
  'ER': { mouthFunnel: 0.4, jawOpen: 0.3 },  // "bird"
  'IH': { mouthSmile: 0.5, mouthOpen: 0.2 },  // "bit"
  'IY': { mouthSmile: 0.7, mouthOpen: 0.3 },  // "beet"
  'UH': { mouthFunnel: 0.5, mouthPucker: 0.3 },  // "book"
  'UW': { mouthFunnel: 0.8, mouthPucker: 0.6 },  // "boot"
  
  // Consonants
  'B': { mouthClose: 1.0 },  // "bat"
  'P': { mouthClose: 1.0 },  // "pat"
  'M': { mouthClose: 1.0 },  // "mat"
  'F': { mouthFunnel: 0.3, jawOpen: 0.2 },  // "fat"
  'V': { mouthFunnel: 0.3, jawOpen: 0.2 },  // "vat"
  'TH': { mouthOpen: 0.3, jawOpen: 0.2 },  // "think"
  'S': { mouthSmile: 0.4, mouthClose: 0.3 },  // "sat"
  'Z': { mouthSmile: 0.4, mouthClose: 0.3 },  // "zap"
  // ... additional phonemes
};
```

**Lip-Sync Generation Algorithm:**

1. Receive phoneme timeline from TTS service
2. For each phoneme:
   - Look up corresponding viseme blend shape weights
   - Create keyframe at phoneme start time
   - Create transition keyframe at phoneme end time
3. Apply co-articulation smoothing:
   - Blend between adjacent phonemes
   - Use 20-30ms transition windows
4. Add micro-movements for naturalness:
   - Slight jaw variations
   - Subtle lip movements during sustained sounds

### Emotional Expression Animation

**Emotion to Blend Shape Mapping:**

```typescript
const EMOTION_EXPRESSIONS: Map<Emotion, BlendShapeWeights> = {
  'neutral': {
    // Relaxed, natural state
    mouthClose: 0.3,
    eyeBlinkLeft: 0.0,
    eyeBlinkRight: 0.0
  },
  'happy': {
    mouthSmile: 0.7,
    cheekSquintLeft: 0.4,
    cheekSquintRight: 0.4,
    eyeSquintLeft: 0.2,
    eyeSquintRight: 0.2
  },
  'sad': {
    mouthFrown: 0.6,
    browInnerUp: 0.5,
    eyeSquintLeft: 0.3,
    eyeSquintRight: 0.3
  },
  'surprised': {
    mouthOpen: 0.6,
    jawOpen: 0.5,
    eyeWideLeft: 0.8,
    eyeWideRight: 0.8,
    browOuterUpLeft: 0.7,
    browOuterUpRight: 0.7
  },
  'thoughtful': {
    mouthClose: 0.4,
    browDownLeft: 0.3,
    browDownRight: 0.3,
    eyeLookUpLeft: 0.2,
    eyeLookUpRight: 0.2
  },
  'concerned': {
    mouthFrown: 0.4,
    browInnerUp: 0.6,
    browDownLeft: 0.2,
    browDownRight: 0.2
  }
};
```

**Expression Application:**
- Expressions are applied as a base layer
- Lip-sync animations are layered on top
- Smooth transitions between emotions (500ms duration)
- Intensity can be modulated (0.0 to 1.0)

### Idle Animation

**Idle Behaviors:**

1. **Breathing Animation:**
   - Subtle chest/shoulder movement
   - Cycle duration: 4-5 seconds
   - Slight head bob synchronized with breathing
   - Implemented via bone transforms, not blend shapes

2. **Blinking Animation:**
   - Random blink intervals: 2-6 seconds
   - Blink duration: 150-200ms
   - Blend shapes: eyeBlinkLeft, eyeBlinkRight
   - Occasional asymmetric blinks for naturalness

3. **Micro-Expressions:**
   - Subtle eyebrow movements
   - Slight mouth adjustments
   - Eye saccades (small eye movements)
   - Frequency: every 5-10 seconds

4. **Gaze Behavior:**
   - Look at camera (user) most of the time
   - Occasional glances away (thinking)
   - Smooth eye movement transitions

**Idle Animation Generator:**

```typescript
interface IdleAnimationGenerator {
  generateBreathing(duration: number): AnimationKeyframe[]
  generateBlink(): AnimationKeyframe[]
  generateMicroExpression(): AnimationKeyframe[]
  generateGazeShift(): AnimationKeyframe[]
  
  // Combines all idle behaviors
  generateIdleSequence(duration: number): Animation
}
```

### Animation Blending

**Blending Strategy:**

Multiple animation layers are combined using weighted blending:

1. **Base Layer (Idle):** Weight 1.0 when not speaking
2. **Expression Layer:** Weight 0.6-0.8 (allows lip-sync to show through)
3. **Lip-Sync Layer:** Weight 1.0 (highest priority for mouth shapes)

**Blending Algorithm:**

```typescript
function blendAnimations(
  animations: Animation[],
  weights: number[]
): AnimationKeyframe[] {
  const blendedKeyframes: AnimationKeyframe[] = [];
  
  // For each timestamp
  for (const timestamp of getAllTimestamps(animations)) {
    const blendedShapes = new Map<string, number>();
    
    // Blend each blend shape across all animations
    for (const [anim, weight] of zip(animations, weights)) {
      const keyframe = anim.getKeyframeAt(timestamp);
      
      for (const [shapeName, shapeWeight] of keyframe.blendshapes) {
        const current = blendedShapes.get(shapeName) || 0;
        blendedShapes.set(shapeName, current + shapeWeight * weight);
      }
    }
    
    // Clamp values to [0, 1]
    for (const [shapeName, value] of blendedShapes) {
      blendedShapes.set(shapeName, Math.max(0, Math.min(1, value)));
    }
    
    blendedKeyframes.push({
      timestamp,
      blendshapes: blendedShapes
    });
  }
  
  return blendedKeyframes;
}
```

### 3D Avatar Model Requirements

**Model Specifications:**
- Format: glTF 2.0 (.glb)
- Polygon count: 10,000-30,000 triangles (optimized for web)
- Blend shapes: Minimum 52 ARKit-compatible shapes
- Textures: PBR materials (albedo, normal, roughness, metallic)
- Rigging: Facial bones optional (blend shapes primary)

**Model Loading and Initialization:**

```typescript
interface AvatarModelLoader {
  loadModel(modelUrl: string): Promise<AvatarModel>
  validateBlendShapes(model: AvatarModel): boolean
  initializeRenderer(canvas: HTMLCanvasElement): void
}

interface AvatarModel {
  mesh: THREE.SkinnedMesh
  blendShapes: Map<string, number>  // name -> index
  materials: THREE.Material[]
  skeleton?: THREE.Skeleton
}
```

### Rendering Pipeline

**Three.js Rendering Setup:**

1. **Scene Setup:**
   - Camera: Perspective camera, FOV 45°
   - Lighting: Three-point lighting (key, fill, rim)
   - Background: Solid color or gradient

2. **Animation Loop:**
   ```typescript
   function animationLoop(timestamp: number) {
     // Update blend shape weights from current keyframe
     updateBlendShapes(timestamp);
     
     // Update idle animations
     updateIdleAnimations(timestamp);
     
     // Render scene
     renderer.render(scene, camera);
     
     // Request next frame
     requestAnimationFrame(animationLoop);
   }
   ```

3. **Performance Optimization:**
   - Target 60 FPS (minimum 30 FPS)
   - Use requestAnimationFrame for smooth rendering
   - Implement frustum culling
   - Use texture compression
   - Implement level-of-detail (LOD) for distant views

## AI Knowledge Base Integration

### Overview

The AI Knowledge Base is the central repository of information that powers the avatar's conversational abilities. It integrates with the NLP Engine to provide accurate, contextual responses and supports dynamic updates from administrators.

### Knowledge Base Architecture

```mermaid
graph TB
    subgraph "Knowledge Base Layer"
        KB_STORE[Knowledge Store]
        VECTOR_DB[Vector Database]
        SEARCH_INDEX[Search Index]
        CACHE[Response Cache]
    end
    
    subgraph "Processing Layer"
        EMBEDDER[Text Embedder]
        RETRIEVER[Semantic Retriever]
        RANKER[Result Ranker]
    end
    
    subgraph "Integration Layer"
        NLP[NLP Engine]
        ADMIN[Admin Service]
    end
    
    ADMIN -->|Add/Update| KB_STORE
    KB_STORE -->|Content| EMBEDDER
    EMBEDDER -->|Embeddings| VECTOR_DB
    KB_STORE -->|Metadata| SEARCH_INDEX
    
    NLP -->|Query| RETRIEVER
    RETRIEVER -->|Semantic Search| VECTOR_DB
    RETRIEVER -->|Keyword Search| SEARCH_INDEX
    RETRIEVER --> RANKER
    RANKER -->|Results| NLP
    
    NLP -->|Check| CACHE
    CACHE -->|Hit| NLP
```

### Knowledge Entry Structure

**Entry Schema:**

```typescript
interface KnowledgeEntry {
  id: string
  title: string
  content: string
  topics: string[]
  metadata: {
    source?: string
    author?: string
    lastUpdated: Date
    version: number
    language: string
    confidence: number  // 0-1, quality score
  }
  embedding?: number[]  // Vector embedding for semantic search
  keywords: string[]  // Extracted keywords for search
  relatedEntries: string[]  // IDs of related entries
}
```

**Entry Types:**

1. **Factual Information:**
   - Definitions, explanations, procedures
   - Structured data (lists, tables)
   - Citations and references

2. **Conversational Patterns:**
   - Common questions and answers
   - Greeting and farewell templates
   - Clarification patterns

3. **Domain Knowledge:**
   - Topic-specific information
   - Technical documentation
   - Educational content

### Semantic Search with Vector Embeddings

**Embedding Generation:**

- Use pre-trained language models (e.g., sentence-transformers)
- Generate 384 or 768-dimensional embeddings
- Embeddings capture semantic meaning of content
- Generated once when entry is added/updated

**Vector Database:**

- Use specialized vector DB (e.g., Pinecone, Weaviate, or Qdrant)
- Supports approximate nearest neighbor (ANN) search
- Fast similarity search across millions of entries
- Cosine similarity for relevance scoring

**Search Process:**

1. User query is embedded using same model
2. Vector DB finds top-k most similar entries
3. Results are ranked by similarity score
4. Minimum relevance threshold applied (e.g., 0.7)

### Hybrid Search Strategy

**Combining Semantic and Keyword Search:**

```typescript
interface HybridSearcher {
  search(query: string, options: SearchOptions): Promise<KnowledgeResult[]>
}

async function hybridSearch(
  query: string,
  options: SearchOptions
): Promise<KnowledgeResult[]> {
  // Parallel search
  const [semanticResults, keywordResults] = await Promise.all([
    vectorDB.similaritySearch(query, options.maxResults),
    searchIndex.keywordSearch(query, options.maxResults)
  ]);
  
  // Merge and re-rank results
  const merged = mergeResults(semanticResults, keywordResults);
  const ranked = rankResults(merged, query);
  
  // Apply filters (topics, confidence threshold)
  const filtered = applyFilters(ranked, options);
  
  return filtered.slice(0, options.maxResults);
}
```

**Ranking Algorithm:**

- Combine semantic similarity score (0-1)
- Keyword match score (0-1)
- Recency boost for recently updated entries
- Topic relevance boost
- Final score: `0.7 * semantic + 0.2 * keyword + 0.1 * recency`

### Knowledge Base Update Propagation

**Update Workflow:**

1. Administrator submits new/updated entry via Admin Panel
2. Entry is validated (format, required fields)
3. Entry is saved to Knowledge Store
4. Embedding is generated asynchronously
5. Vector DB is updated with new embedding
6. Search index is updated with keywords
7. Response cache is invalidated for affected queries
8. Update completes within 5 seconds (requirement 7.4)

**Cache Invalidation Strategy:**

```typescript
interface CacheInvalidator {
  invalidateByEntry(entryId: string): Promise<void>
  invalidateByTopic(topic: string): Promise<void>
  invalidateAll(): Promise<void>
}

// When entry is updated
async function onEntryUpdate(entry: KnowledgeEntry) {
  // Invalidate cached responses that used this entry
  await cacheInvalidator.invalidateByEntry(entry.id);
  
  // Invalidate cached responses for affected topics
  for (const topic of entry.topics) {
    await cacheInvalidator.invalidateByTopic(topic);
  }
}
```

### Response Generation with Knowledge Base

**Integration with NLP Engine:**

```typescript
async function generateResponse(
  intent: Intent,
  context: ConversationContext,
  config: AvatarConfig
): Promise<GeneratedResponse> {
  // 1. Query knowledge base
  const knowledgeResults = await knowledgeBase.search(
    intent.query,
    {
      maxResults: 5,
      minRelevance: 0.7,
      topics: context.currentTopic ? [context.currentTopic] : undefined
    }
  );
  
  // 2. Check if sufficient information found
  if (knowledgeResults.length === 0 || knowledgeResults[0].relevance < 0.7) {
    return generateOutOfScopeResponse(intent, context);
  }
  
  // 3. Synthesize response from knowledge
  const responseText = synthesizeResponse(
    knowledgeResults,
    intent,
    context,
    config.responseStyle
  );
  
  // 4. Determine emotion based on content
  const emotion = determineEmotion(responseText, intent);
  
  // 5. Extract citations
  const citations = knowledgeResults.map(r => r.entry.id);
  
  return {
    text: responseText,
    emotion,
    citations,
    suggestedFollowUps: generateFollowUps(knowledgeResults, context)
  };
}
```

**Response Synthesis:**

- Combine information from multiple knowledge entries
- Apply personality settings (formality, verbosity)
- Ensure coherence and natural language flow
- Add citations if configured
- Limit response length based on config

### Knowledge Base Administration

**Admin Panel Features:**

1. **Content Management:**
   - CRUD operations for knowledge entries
   - Bulk import/export (CSV, JSON)
   - Version history and rollback
   - Duplicate detection

2. **Topic Organization:**
   - Create topic hierarchies
   - Assign entries to multiple topics
   - Set topic boundaries and scope
   - Enable/disable topics

3. **Quality Control:**
   - Review and approve new entries
   - Flag low-quality or outdated content
   - Set confidence scores
   - Monitor usage analytics

4. **Search Testing:**
   - Test queries against knowledge base
   - Preview search results and rankings
   - Analyze coverage gaps
   - Identify frequently asked but unanswered questions

### Knowledge Base Scaling

**Performance Considerations:**

- **Small Scale (<10,000 entries):**
  - In-memory search with simple indexing
  - PostgreSQL with full-text search
  - Response time: <100ms

- **Medium Scale (10,000-100,000 entries):**
  - Dedicated vector database
  - Redis caching layer
  - Response time: <200ms

- **Large Scale (>100,000 entries):**
  - Distributed vector database
  - Multi-level caching
  - Query optimization and pre-computation
  - Response time: <500ms

**Caching Strategy:**

- Cache frequent queries (LRU cache)
- Cache size: 1000-10,000 entries
- TTL: 1 hour (invalidated on updates)
- Cache hit rate target: >70%

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Voice and Text Input Properties

**Property 1: Speech transcription latency bound**
*For any* audio input provided to the Speech-to-Text Engine, transcription should complete within 2 seconds.
**Validates: Requirements 1.1**

**Property 2: Noise-filtered transcription accuracy**
*For any* audio input containing background noise, the Speech-to-Text Engine should produce transcription with accuracy comparable to clean audio (within 10% word error rate difference).
**Validates: Requirements 1.2**

**Property 3: Speech boundary detection**
*For any* audio stream with a pause exceeding 3 seconds, the system should process the accumulated speech as a complete input.
**Validates: Requirements 1.4**

**Property 4: Text input immediate processing**
*For any* text input submitted by a user, the system should begin processing immediately without artificial delay.
**Validates: Requirements 2.1**

**Property 5: Input focus pauses speech**
*For any* active avatar speech output, focusing the text input field should immediately pause or stop the audio playback.
**Validates: Requirements 2.2**

### Natural Language Understanding Properties

**Property 6: Intent extraction latency bound**
*For any* user input text, the NLP Engine should extract intent within 1 second.
**Validates: Requirements 3.1**

**Property 7: In-scope question retrieval**
*For any* question whose answer exists in the Knowledge Base, the NLP Engine should retrieve relevant information that contains the answer.
**Validates: Requirements 3.2**

**Property 8: Ambiguity triggers clarification**
*For any* user input that the NLP Engine classifies as ambiguous (confidence below threshold), the system should respond with a clarifying question rather than a direct answer.
**Validates: Requirements 3.3**

**Property 9: Out-of-scope handling**
*For any* user input outside the Knowledge Base scope, the system should inform the user and suggest related topics that are within scope.
**Validates: Requirements 3.4**

### Avatar Animation Properties

**Property 10: Lip-sync timing alignment**
*For any* speech audio with phoneme timeline, the Animation Controller should generate lip-sync keyframes where phoneme timestamps match animation timestamps within 50ms tolerance.
**Validates: Requirements 4.1**

**Property 11: Emotion-appropriate expressions**
*For any* generated response with emotion metadata, the Avatar should display facial expressions matching that emotion category.
**Validates: Requirements 4.2**

**Property 12: Idle animation generation**
*For any* period where the Avatar is not speaking (idle state), the system should generate subtle breathing and blinking animations.
**Validates: Requirements 4.3**

### Voice Output Properties

**Property 13: Text-to-speech audio generation**
*For any* text response generated by the NLP Engine, the Text-to-Speech Engine should produce audio output.
**Validates: Requirements 5.1**

**Property 14: Speech visual indicator**
*For any* avatar speech output that begins playing, the system should display a visual indicator on the avatar.
**Validates: Requirements 5.2**

**Property 15: Speech interruption handling**
*For any* ongoing avatar speech, a user interruption should immediately stop the audio output.
**Validates: Requirements 5.4**

### Conversation Session Properties

**Property 16: History preservation**
*For any* active conversation session, all conversation turns should be stored in the session history and remain accessible.
**Validates: Requirements 6.1**

**Property 17: Context-aware reference resolution**
*For any* user input containing references to previous conversation topics, the NLP Engine should resolve those references using conversation history.
**Validates: Requirements 6.2**

**Property 18: Fresh session initialization**
*For any* newly created conversation session, the conversation context should be empty (no history from previous sessions).
**Validates: Requirements 6.3**

**Property 19: Session timeout cleanup**
*For any* conversation session inactive for more than 30 minutes, the system should end the session and clear its context.
**Validates: Requirements 6.4**

### Knowledge Base Management Properties

**Property 20: Knowledge entry validation and storage**
*For any* valid knowledge entry submitted by an administrator, the system should validate the format and successfully store it in the Knowledge Base.
**Validates: Requirements 7.2**

**Property 21: Topic-based categorization**
*For any* knowledge entry assigned to specific topics, querying by those topics should return that entry in the results.
**Validates: Requirements 7.3**

**Property 22: Knowledge update propagation**
*For any* knowledge base update saved by an administrator, the changes should be available to the Avatar within 5 seconds.
**Validates: Requirements 7.4**

### Avatar Configuration Properties

**Property 23: Personality setting application**
*For any* personality setting modification, subsequent responses generated by the NLP Engine should reflect the new personality parameters.
**Validates: Requirements 8.1**

**Property 24: Response style matching**
*For any* response style configuration, generated responses should exhibit characteristics matching that style (tone, formality, verbosity).
**Validates: Requirements 8.3**

**Property 25: Configuration validation**
*For any* invalid configuration settings submitted, the system should reject them with validation errors before applying.
**Validates: Requirements 8.4**

### Topic Management Properties

**Property 26: Topic creation and availability**
*For any* new topic created by an administrator, it should appear in the available conversation topics list.
**Validates: Requirements 9.1**

**Property 27: Topic boundary enforcement**
*For any* user query that falls outside defined topic boundaries, the Avatar should redirect the user back to within-boundary topics.
**Validates: Requirements 9.2**

**Property 28: Disabled topic handling**
*For any* topic that is disabled, user queries about that topic should receive a response indicating the topic is unavailable.
**Validates: Requirements 9.4**

### Multi-Modal Interaction Properties

**Property 29: Context preservation across mode switches**
*For any* conversation context and any input mode switch (voice to text or text to voice), the conversation context should remain unchanged.
**Validates: Requirements 10.1, 10.2**

**Property 30: Simultaneous mode availability**
*For any* point during a conversation session, both voice and text input modes should be functional and available.
**Validates: Requirements 10.4**

### Response Accuracy Properties

**Property 31: Source material matching**
*For any* response providing information from the Knowledge Base, the response content should accurately reflect the source material (no contradictions or fabrications).
**Validates: Requirements 11.1**

**Property 32: Uncertainty communication**
*For any* query where the NLP Engine has low confidence (below threshold), the response should explicitly communicate uncertainty to the user.
**Validates: Requirements 11.2**

**Property 33: Honest inability acknowledgment**
*For any* question the system cannot answer, the response should clearly state inability rather than providing incorrect or fabricated information.
**Validates: Requirements 11.3**

**Property 34: Source citation inclusion**
*For any* response providing factual information from the Knowledge Base, the response should include citations or references to the source entries.
**Validates: Requirements 11.4**

### Performance Properties

**Property 35: Response generation latency**
*For any* user input received, the system should begin generating a response within 2 seconds.
**Validates: Requirements 12.1**

**Property 36: Animation frame rate**
*For any* active avatar animation, the Animation Controller should render at a minimum of 30 frames per second.
**Validates: Requirements 12.2**

### Accessibility Properties

**Property 37: Keyboard navigation completeness**
*For any* interactive element in the User Interface, it should be accessible and operable via keyboard navigation.
**Validates: Requirements 14.1**

**Property 38: Caption synchronization**
*For any* avatar speech output, synchronized text captions should be displayed with timing matching the audio within 200ms.
**Validates: Requirements 14.2**

**Property 39: Audio control effectiveness**
*For any* user adjustment to speech rate or volume, the subsequent audio output should reflect the adjusted parameters.
**Validates: Requirements 14.4**

### Authentication and Authorization Properties

**Property 40: Role-based access control**
*For any* authenticated user attempting to access the Admin Panel, access should be granted if and only if the user has Administrator privileges.
**Validates: Requirements 15.2**

**Property 41: Session timeout enforcement**
*For any* administrator session inactive for 15 minutes, subsequent requests should require re-authentication.
**Validates: Requirements 15.4**

## Error Handling

### Error Categories and Strategies

**1. Input Processing Errors**

*Speech-to-Text Failures:*
- Microphone access denied
- Audio quality too poor for transcription
- Unsupported audio format
- Service timeout or unavailability

*Strategy:* Graceful degradation to text input mode. Display clear error message and automatically switch to text input field.

*Text Input Errors:*
- Empty input submission
- Excessively long input (>1000 characters)
- Special character encoding issues

*Strategy:* Client-side validation with immediate feedback. Prevent submission of invalid input.

**2. NLP Processing Errors**

*Intent Extraction Failures:*
- Completely unintelligible input
- Multiple conflicting intents detected
- Service unavailability

*Strategy:* Request clarification from user. If service is down, queue the request and notify user of delay.

*Knowledge Retrieval Errors:*
- Database connection failure
- Query timeout
- Corrupted knowledge entries

*Strategy:* Return cached responses if available. Otherwise, inform user of temporary unavailability and log error for admin review.

**3. Output Generation Errors**

*Text-to-Speech Failures:*
- Service unavailability
- Unsupported text characters
- Audio encoding errors

*Strategy:* Fall back to text-only display. Show response text with visual formatting to maintain engagement.

*Animation Rendering Errors:*
- WebGL context loss
- Insufficient GPU resources
- Model loading failure

*Strategy:* Fall back to static avatar image or simplified 2D animation. Maintain conversation functionality.

**4. Session Management Errors**

*Session Creation Failures:*
- Database unavailability
- Maximum concurrent sessions reached
- Authentication service down

*Strategy:* Queue user requests and display wait time estimate. Implement exponential backoff for retries.

*Session Timeout Handling:*
- Unexpected disconnection
- Browser crash recovery
- Network interruption

*Strategy:* Implement session recovery with conversation history restoration. Allow users to resume from last known state.

**5. Admin Panel Errors**

*Configuration Update Failures:*
- Invalid configuration format
- Conflicting settings
- Database write failure

*Strategy:* Validate all inputs before submission. Implement atomic transactions for configuration updates. Provide detailed validation error messages.

*Knowledge Base Update Errors:*
- Duplicate entries
- Invalid content format
- Storage quota exceeded

*Strategy:* Pre-validate entries before submission. Implement versioning to allow rollback. Provide clear error messages with correction guidance.

### Error Logging and Monitoring

All errors should be logged with:
- Timestamp
- Error category and severity
- User/session context
- Stack trace (for system errors)
- User impact description

Critical errors (service unavailability, data corruption) should trigger immediate alerts to administrators.

### Error Recovery Patterns

**Retry with Exponential Backoff:**
- Applied to: External service calls (STT, TTS, NLP)
- Initial retry: 1 second
- Maximum retries: 3
- Backoff multiplier: 2x

**Circuit Breaker:**
- Applied to: Knowledge Base queries, external API calls
- Failure threshold: 5 consecutive failures
- Timeout period: 30 seconds
- Half-open test: Single request after timeout

**Graceful Degradation:**
- Priority order: Core conversation > Voice output > Animation
- Minimum viable experience: Text-based conversation with static avatar
- Progressive enhancement when services recover

## Testing Strategy

### Dual Testing Approach

The AI Interactive Avatar Assistant requires both unit testing and property-based testing to ensure comprehensive correctness:

**Unit Tests** focus on:
- Specific examples of correct behavior
- Edge cases (empty inputs, boundary values, special characters)
- Error conditions and recovery paths
- Integration points between components
- Specific conversation scenarios

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Invariants that must be maintained
- Performance bounds and timing constraints
- State consistency across operations

Both testing approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across the input space.

### Property-Based Testing Configuration

**Testing Library:** We will use **fast-check** for TypeScript/JavaScript components (User Interface, API Gateway) and **Hypothesis** for Python components (NLP Engine, backend services).

**Test Configuration:**
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `// Feature: ai-interactive-avatar-assistant, Property {number}: {property_text}`

**Example Property Test Structure:**

```typescript
// Feature: ai-interactive-avatar-assistant, Property 1: Speech transcription latency bound
test('speech transcription completes within 2 seconds', async () => {
  await fc.assert(
    fc.asyncProperty(
      fc.audioBlob(), // custom generator for audio samples
      async (audio) => {
        const startTime = Date.now();
        const result = await speechToTextService.transcribe(audio);
        const duration = Date.now() - startTime;
        
        expect(duration).toBeLessThan(2000);
        expect(result.text).toBeDefined();
      }
    ),
    { numRuns: 100 }
  );
});
```

### Unit Testing Strategy

**Component-Level Tests:**

*User Interface Module:*
- Test voice capture start/stop
- Test text input submission
- Test avatar rendering with mock animation data
- Test mode switching UI behavior
- Test error message display

*Conversation Service:*
- Test session creation and lifecycle
- Test context management
- Test interruption handling
- Test concurrent session handling

*Speech-to-Text Service:*
- Test various audio formats
- Test noise filtering with known noisy samples
- Test speech boundary detection
- Test error handling for invalid audio

*NLP Engine:*
- Test intent extraction for common queries
- Test knowledge retrieval accuracy
- Test clarification question generation
- Test out-of-scope detection

*Text-to-Speech Service:*
- Test audio generation for various text inputs
- Test phoneme timeline generation
- Test voice configuration application
- Test special character handling

*Animation Controller:*
- Test lip-sync generation from phonemes
- Test emotion-to-expression mapping
- Test idle animation generation
- Test animation blending

*Knowledge Base:*
- Test CRUD operations
- Test search functionality
- Test topic-based filtering
- Test concurrent access

*Admin Panel:*
- Test authentication flow
- Test configuration updates
- Test knowledge entry management
- Test topic management

**Integration Tests:**

- End-to-end conversation flow (voice input → response → animation)
- Mode switching during active conversation
- Knowledge base update propagation to active sessions
- Configuration changes affecting ongoing conversations
- Error recovery across component boundaries

**Performance Tests:**

- Response latency under normal load
- Animation frame rate consistency
- Concurrent session handling
- Knowledge base query performance with large datasets

### Test Data Generation

**For Property-Based Tests:**

Custom generators needed:
- `fc.audioBlob()`: Generate valid audio samples with varying characteristics
- `fc.conversationContext()`: Generate realistic conversation contexts
- `fc.knowledgeEntry()`: Generate valid knowledge base entries
- `fc.userInput()`: Generate diverse user inputs (questions, statements, commands)
- `fc.avatarConfig()`: Generate valid configuration objects

**For Unit Tests:**

Fixture data:
- Sample audio files (clean, noisy, various languages)
- Curated conversation scenarios
- Knowledge base test dataset
- Configuration presets for different use cases

### Continuous Testing

- Run unit tests on every commit
- Run property tests on pull requests
- Run integration tests nightly
- Run performance tests weekly
- Monitor production error rates and add regression tests

### Coverage Goals

- Unit test coverage: >80% for all components
- Property test coverage: All 41 correctness properties implemented
- Integration test coverage: All critical user flows
- Error path coverage: All error handling branches tested
