+# Meshtastic Web - Comprehensive Technical Documentation
+
+## Table of Contents
+
+1. [Project Overview](#project-overview)
+2. [Architecture](#architecture)
+3. [Technologies and Stack](#technologies-and-stack)
+4. [Code Structure and Organization](#code-structure-and-organization)
+5. [Deep Dive into the Code](#deep-dive-into-the-code)
+6. [Setup, Development, and Deployment](#setup-development-and-deployment)
+7. [Best Practices and Contributions](#best-practices-and-contributions)
+8. [Appendix](#appendix)
+
+---
+
+## Project Overview
+
+### Introduction
+
+Meshtastic Web is the official web interface for the [Meshtastic](https://meshtastic.org) mesh networking project, designed to provide a comprehensive web-based client for interacting with Meshtastic devices. The project serves as a bridge between users and their mesh network nodes, enabling configuration, messaging, mapping, and monitoring capabilities through a modern web interface.
+
+### Purpose and Target Users
+
+**Primary Purpose:**
+- Provide a web-based interface for Meshtastic mesh network devices
+- Enable device configuration, messaging, and network monitoring
+- Support multiple connection methods (Bluetooth, Serial, HTTP)
+- Offer real-time communication and visualization capabilities
+
+**Target Users:**
+- Mesh network enthusiasts and operators
+- Emergency communication coordinators
+- IoT developers working with Meshtastic devices
+- Technical users requiring advanced network configuration
+- General users seeking an intuitive mesh communication interface
+
+### Main Features
+
+- **Multi-Transport Connectivity**: Support for Web Bluetooth, Web Serial, and HTTP connections
+- **Real-time Messaging**: Direct and broadcast messaging with delivery tracking
+- **Interactive Mapping**: Node visualization with position tracking and waypoints
+- **Device Configuration**: Comprehensive device and module configuration management
+- **Channel Management**: Create and manage communication channels
+- **Node Monitoring**: Real-time node status and telemetry data
+- **Internationalization**: Multi-language support (English, German, Finnish, Swedish)
+- **Responsive Design**: Modern UI that works across desktop and mobile devices
+
+### Project History and Ecosystem Context
+
+Meshtastic Web is part of the broader Meshtastic ecosystem, which focuses on creating affordable, long-range mesh communication networks using LoRa radio technology. The web client complements:
+
+- **Meshtastic Firmware**: The core firmware running on ESP32 and other compatible devices
+- **Mobile Applications**: Android and iOS apps for mobile device connectivity
+- **Python CLI**: Command-line interface for advanced users and automation
+- **Hardware Ecosystem**: Various supported LoRa radio modules and devices
+
+The project follows a monorepo structure, consolidating the web interface with supporting JavaScript libraries to provide a unified development experience.
+
+---
+
+## Architecture
+
+### High-Level System Architecture
+
+The Meshtastic Web application follows a modern, modular architecture built around React.js with TypeScript. The system is designed as a client-side application that connects directly to Meshtastic devices through various transport layers.
+
+```mermaid
+graph TB
+    subgraph "User Interface Layer"
+        UI[React Components]
+        Router[TanStack Router]
+        I18n[i18next]
+    end
+    
+    subgraph "State Management Layer"
+        AppStore[App Store - Zustand]
+        DeviceStore[Device Store - Zustand]
+        MessageStore[Message Store - Zustand]
+    end
+    
+    subgraph "Core Business Logic"
+        MeshDevice[MeshDevice Class]
+        EventSystem[Event System]
+        PacketQueue[Packet Queue]
+        Subscriptions[Event Subscriptions]
+    end
+    
+    subgraph "Transport Layer"
+        WebBT[Web Bluetooth]
+        WebSerial[Web Serial]
+        HTTP[HTTP Transport]
+    end
+    
+    subgraph "External Systems"
+        Device[Meshtastic Device]
+        Maps[MapLibre Maps]
+        Protobufs[Protocol Buffers]
+    end
+    
+    UI --> Router
+    UI --> AppStore
+    UI --> DeviceStore
+    UI --> MessageStore
+    
+    AppStore --> MeshDevice
+    DeviceStore --> MeshDevice
+    MessageStore --> Subscriptions
+    
+    MeshDevice --> EventSystem
+    MeshDevice --> PacketQueue
+    MeshDevice --> WebBT
+    MeshDevice --> WebSerial
+    MeshDevice --> HTTP
+    
+    WebBT --> Device
+    WebSerial --> Device
+    HTTP --> Device
+    
+    UI --> Maps
+    MeshDevice --> Protobufs
+    Subscriptions --> EventSystem
+```
+
+### Core Design Principles
+
+1. **Modularity**: Clear separation between transport layers, business logic, and UI components
+2. **Event-Driven Architecture**: Reactive system based on device events and state changes
+3. **Type Safety**: Comprehensive TypeScript usage with strict configuration
+4. **Immutable State**: Immer-based state updates for predictable state management
+5. **Transport Abstraction**: Unified interface for different connection methods
+6. **Real-time Responsiveness**: Immediate UI updates based on device communication
+
+### Data Flow Architecture
+
+The application follows a unidirectional data flow pattern:
+
+```mermaid
+sequenceDiagram
+    participant Device
+    participant Transport
+    participant MeshDevice
+    participant EventSystem
+    participant Subscriptions
+    participant Store
+    participant UI
+    
+    Device->>Transport: Raw packet data
+    Transport->>MeshDevice: Decoded packets
+    MeshDevice->>EventSystem: Typed events
+    EventSystem->>Subscriptions: Event notifications
+    Subscriptions->>Store: State updates
+    Store->>UI: Re-render triggers
+    
+    UI->>Store: User actions
+    Store->>MeshDevice: Commands
+    MeshDevice->>Transport: Outgoing packets
+    Transport->>Device: Device communication
+```
+
+### Component Relationships
+
+- **Transport Layer**: Handles device-specific communication protocols
+- **Core Layer**: Manages device state, packet processing, and business logic  
+- **Store Layer**: Maintains application state using Zustand with Immer
+- **UI Layer**: React components with TanStack Router for navigation
+- **Utility Layer**: Shared utilities, validation, and helper functions
+
+---
+
+## Technologies and Stack
+
+### Programming Languages and Frameworks
+
+**Primary Languages:**
+- **TypeScript 5.8.3**: Primary language for type-safe development
+- **JavaScript (ES2022)**: Target compilation for modern browser support
+
+**Frontend Framework:**
+- **React 19.1.0**: Core UI framework with modern hooks and concurrent features
+- **React DOM 19.1.0**: DOM rendering layer
+
+### Build Tools and Development Environment
+
+**Build System:**
+- **Vite 7.0.4**: Modern build tool with hot module replacement
+- **@vitejs/plugin-react 4.6.0**: React integration for Vite
+- **tsdown 0.13.4**: TypeScript compilation for package publishing
+
+**Package Management:**
+- **pnpm**: Efficient package manager with workspace support
+- **pnpm workspaces**: Monorepo management for multiple packages
+
+**Code Quality:**
+- **Biome 2.0.6**: Modern linter and formatter (replaces ESLint/Prettier)
+- **TypeScript strict mode**: Enhanced type checking and safety
+- **Vitest 3.2.4**: Modern testing framework
+
+### UI and Styling
+
+**Component Libraries:**
+- **Radix UI**: Headless, accessible component primitives
+  - Dialog, Dropdown, Select, Slider, Toast, and more
+- **Lucide React 0.525.0**: Modern icon library
+- **class-variance-authority 0.7.1**: Type-safe styling variants
+
+**Styling:**
+- **Tailwind CSS 4.1.11**: Utility-first CSS framework
+- **@tailwindcss/vite 4.1.11**: Vite integration for Tailwind
+- **tailwind-merge 3.3.1**: Utility for merging Tailwind classes
+- **tailwindcss-animate 1.0.7**: Animation utilities
+
+### State Management and Data Flow
+
+**State Management:**
+- **Zustand 5.0.6**: Lightweight state management library
+- **Immer 10.1.1**: Immutable state updates with mutable syntax
+
+**Routing:**
+- **@tanstack/react-router 1.127.9**: Type-safe routing solution
+- **@tanstack/router-cli 1.127.8**: Code generation for routes
+
+### Meshtastic Core Dependencies
+
+**Protocol Handling:**
+- **@bufbuild/protobuf 2.6.0**: Protocol Buffers implementation
+- **@meshtastic/protobufs**: Meshtastic protocol definitions
+- **@meshtastic/core**: Core Meshtastic functionality (workspace package)
+
+**Transport Layers:**
+- **@meshtastic/transport-web-bluetooth**: Web Bluetooth API integration
+- **@meshtastic/transport-web-serial**: Web Serial API integration  
+- **@meshtastic/transport-http**: HTTP-based communication
+
+### Mapping and Geospatial
+
+**Mapping:**
+- **MapLibre GL 5.6.1**: Open-source mapping library
+- **react-map-gl 8.0.4**: React bindings for MapLibre
+- **@turf/turf 7.2.0**: Geospatial analysis and manipulation
+
+### Internationalization and Localization
+
+**i18n Framework:**
+- **i18next 25.3.2**: Internationalization framework
+- **react-i18next 15.6.0**: React integration for i18next
+- **i18next-browser-languagedetector 8.2.0**: Browser language detection
+- **i18next-http-backend 3.0.2**: HTTP backend for loading translations
+
+### Form Handling and Validation
+
+**Forms:**
+- **react-hook-form 7.60.0**: Performant forms with minimal re-renders
+- **@hookform/resolvers 5.1.1**: Validation resolver integration
+- **zod 4.0.5**: TypeScript-first schema validation
+
+### Utility Libraries
+
+**Data Manipulation:**
+- **base64-js 1.5.1**: Base64 encoding/decoding
+- **crypto-random-string 5.0.0**: Cryptographically secure random strings
+- **js-cookie 3.0.5**: Cookie manipulation utilities
+- **idb-keyval 6.2.2**: IndexedDB key-value storage
+
+**Cryptography:**
+- **@noble/curves 1.9.2**: Elliptic curve cryptography
+
+### Development and Testing
+
+**Testing:**
+- **@testing-library/react 16.3.0**: React component testing utilities
+- **@testing-library/jest-dom 6.6.3**: Custom Jest matchers for DOM
+- **@testing-library/user-event 14.6.1**: User interaction simulation
+- **happy-dom 18.0.1**: Lightweight DOM implementation for testing
+
+**Development Tools:**
+- **@tanstack/react-router-devtools**: Router debugging tools
+- **simple-git-hooks 2.13.0**: Git hooks management
+
+### Technology Selection Rationale
+
+**React**: Chosen for its mature ecosystem, excellent TypeScript support, and strong community
+**Vite**: Selected for fast development builds and modern ES module support
+**Zustand**: Preferred over Redux for its simplicity and TypeScript integration
+**TanStack Router**: Type-safe routing with excellent developer experience
+**Tailwind CSS**: Utility-first approach for rapid UI development
+**Biome**: Modern alternative to ESLint/Prettier with better performance
+**pnpm**: Efficient package management for monorepo structure
+
+---
+
+## Code Structure and Organization
+
+### Directory Tree Structure
+
+```
+meshtastic-web/
+├── packages/
+│   ├── web/                          # Main web application
+│   │   ├── src/
+│   │   │   ├── components/           # React components
+│   │   │   │   ├── generic/          # Reusable generic components
+│   │   │   │   ├── PageComponents/   # Page-specific components
+│   │   │   │   ├── UI/              # Base UI components
+│   │   │   │   ├── CommandPalette/   # Command palette functionality
+│   │   │   │   ├── Dialog/          # Modal dialogs
+│   │   │   │   └── Form/            # Form components
+│   │   │   ├── core/                # Core business logic
+│   │   │   │   ├── dto/             # Data Transfer Objects
+│   │   │   │   ├── hooks/           # Custom React hooks
+│   │   │   │   ├── stores/          # Zustand state stores
+│   │   │   │   └── utils/           # Utility functions
+│   │   │   ├── pages/               # Route components
+│   │   │   │   ├── Dashboard/       # Dashboard page
+│   │   │   │   ├── Messages/        # Messaging interface
+│   │   │   │   ├── Map/             # Mapping interface
+│   │   │   │   ├── Config/          # Device configuration
+│   │   │   │   └── Nodes/           # Node management
+│   │   │   ├── validation/          # Form validation schemas
+│   │   │   ├── tests/               # Test files
+│   │   │   ├── App.tsx              # Main application component
+│   │   │   ├── index.tsx            # Application entry point
+│   │   │   ├── routes.tsx           # Route definitions
+│   │   │   └── i18n-config.ts       # Internationalization setup
+│   │   ├── public/                  # Static assets
+│   │   │   └── i18n/                # Translation files
+│   │   ├── infra/                   # Infrastructure files
+│   │   │   └── Containerfile        # Docker configuration
+│   │   ├── package.json             # Package dependencies
+│   │   ├── vite.config.ts           # Vite configuration
+│   │   └── tsconfig.json            # TypeScript configuration
+│   ├── core/                        # Core Meshtastic functionality
+│   │   ├── src/
+│   │   │   ├── meshDevice.ts        # Main device class
+│   │   │   ├── types.ts             # Type definitions
+│   │   │   ├── constants.ts         # Constants
+│   │   │   └── utils/               # Utility functions
+│   │   ├── mod.ts                   # Module entry point
+│   │   └── package.json             # Package configuration
+│   ├── transport-web-bluetooth/     # Web Bluetooth transport
+│   │   ├── src/
+│   │   │   └── transport.ts         # Bluetooth transport implementation
+│   │   ├── mod.ts                   # Module entry point
+│   │   └── package.json             # Package configuration
+│   ├── transport-web-serial/        # Web Serial transport
+│   │   ├── src/
+│   │   │   └── transport.ts         # Serial transport implementation
+│   │   ├── mod.ts                   # Module entry point
+│   │   └── package.json             # Package configuration
+│   ├── transport-http/              # HTTP transport
+│   └── transport-node/              # Node.js transport
+├── .github/                         # GitHub workflows and templates
+├── .vscode/                         # VS Code configuration
+├── package.json                     # Root package configuration
+├── pnpm-workspace.yaml             # pnpm workspace configuration
+├── tsconfig.base.json              # Base TypeScript configuration
+├── biome.json                      # Biome linter/formatter configuration
+└── README.md                       # Project documentation
+```
+
+### Key Entry Points
+
+**Application Entry Point:**
+- `packages/web/src/index.tsx`: Main application bootstrap
+- `packages/web/src/App.tsx`: Root application component
+- `packages/web/src/routes.tsx`: Route configuration
+
+**Configuration Files:**
+- `packages/web/vite.config.ts`: Build configuration with plugins and aliases
+- `tsconfig.base.json`: Shared TypeScript configuration
+- `biome.json`: Code quality and formatting rules
+
+### Naming Conventions and Standards
+
+**File Naming:**
+- Components: PascalCase (e.g., `MessageItem.tsx`)
+- Utilities: camelCase (e.g., `randId.ts`)
+- Pages: PascalCase with index files (e.g., `Dashboard/index.tsx`)
+- Types: PascalCase interfaces/types (e.g., `MessageStore`)
+
+**Directory Organization:**
+- Feature-based grouping for components
+- Separation of concerns between UI, business logic, and data
+- Co-location of related files within feature directories
+
+**Import Aliases:**
+- `@app`: Root application source (`./src`)
+- `@components`: Components directory
+- `@core`: Core business logic
+- `@pages`: Page components
+
+### Coding Standards
+
+**TypeScript Configuration:**
+- Strict mode enabled with comprehensive type checking
+- No unchecked indexed access
+- No fallthrough cases in switch statements
+- Force consistent casing in file names
+
+**Code Quality:**
+- Biome for consistent formatting and linting
+- 80-character line width
+- 2-space indentation
+- Double quotes for strings
+- Semicolons required
+
+---
+
+## Deep Dive into the Code
+
+### State Management Architecture
+
+#### App Store (`packages/web/src/core/stores/appStore/index.ts`)
+
+The App Store manages global application state using Zustand with Immer for immutable updates.
+
+```typescript
+interface AppState {
+  selectedDevice: number;           // Currently selected device ID
+  devices: { id: number; num: number }[];  // Available devices
+  rasterSources: RasterSource[];    // Map layer sources
+  commandPaletteOpen: boolean;      // Command palette visibility
+  connectDialogOpen: boolean;       // Connection dialog state
+  nodeNumDetails: number;           // Selected node for details
+  errors: ErrorState[];            // Form validation errors
+}
+```
+
+**Key Features:**
+- **Device Management**: Track connected devices and current selection
+- **UI State**: Manage modal dialogs and interface components
+- **Error Handling**: Centralized error state with field-specific messages
+- **Map Configuration**: Dynamic raster source management for mapping
+
+**State Update Pattern:**
+```typescript
+setConnectDialogOpen: (open: boolean) => {
+  set(
+    produce<AppState>((draft) => {
+      draft.connectDialogOpen = open;
+    }),
+  );
+}
+```
+
+#### Device Store (`packages/web/src/core/stores/deviceStore/index.ts`)
+
+The Device Store manages individual device state and configuration.
+
+```typescript
+interface Device {
+  id: number;
+  status: Types.DeviceStatusEnum;
+  channels: Map<Types.ChannelNumber, Protobuf.Channel.Channel>;
+  config: Protobuf.LocalOnly.LocalConfig;
+  moduleConfig: Protobuf.LocalOnly.LocalModuleConfig;
+  hardware: Protobuf.Mesh.MyNodeInfo;
+  nodesMap: Map<number, Protobuf.Mesh.NodeInfo>;
+  connection?: MeshDevice;
+  // ... additional properties
+}
+```
+
+**Core Functionality:**
+- **Configuration Management**: Handle device and module configurations
+- **Node Tracking**: Maintain network topology and node information
+- **Channel Management**: Manage communication channels
+- **Real-time Updates**: Process incoming packets and update state
+
+**Configuration Handling:**
+```typescript
+getEffectiveConfig<K extends ValidConfigType>(
+  payloadVariant: K,
+): Protobuf.LocalOnly.LocalConfig[K] | undefined {
+  // Returns working config if available, otherwise current config
+  return this.getWorkingConfig(payloadVariant) ?? 
+         this.config[payloadVariant];
+}
+```
+
+#### Message Store (`packages/web/src/core/stores/messageStore/index.ts`)
+
+Manages messaging state with separate handling for direct and broadcast messages.
+
+```typescript
+interface MessageStore {
+  messages: {
+    direct: Map<ConversationId, MessageLogMap>;
+    broadcast: Map<ChannelId, MessageLogMap>;
+  };
+  draft: Map<Types.Destination, string>;
+  activeChat: number;
+  chatType: MessageType;
+}
+```
+
+**Message Organization:**
+- **Direct Messages**: Organized by conversation ID (sorted node numbers)
+- **Broadcast Messages**: Organized by channel ID
+- **Draft Management**: Persist message drafts per destination
+- **State Tracking**: Message delivery status and acknowledgments
+
+### Core Device Communication
+
+#### MeshDevice Class (`packages/core/src/meshDevice.ts`)
+
+The central class managing device communication and protocol handling.
+
+```typescript
+export class MeshDevice {
+  public transport: Transport;
+  public log: Logger<unknown>;
+  protected deviceStatus: DeviceStatusEnum;
+  public configId: number;
+  public queue: Queue;
+  public events: EventSystem;
+  public xModem: Xmodem;
+}
+```
+
+**Key Responsibilities:**
+- **Transport Management**: Abstract interface to different connection methods
+- **Packet Processing**: Handle incoming/outgoing protocol buffer messages
+- **Event System**: Emit typed events for different packet types
+- **Configuration**: Manage device configuration with lockstep verification
+- **Queue Management**: Handle packet transmission with retry logic
+
+**Packet Processing Flow:**
+```typescript
+constructor(transport: Transport, configId?: number) {
+  // Initialize transport and event system
+  this.transport.fromDevice.pipeTo(decodePacket(this));
+  
+  // Subscribe to events for state management
+  this.events.onDeviceStatus.subscribe((status) => {
+    this.deviceStatus = status;
+  });
+}
+```
+
+#### Transport Layer Implementation
+
+**Web Bluetooth Transport (`packages/transport-web-bluetooth/src/transport.ts`):**
+
+```typescript
+export class TransportWebBluetooth implements Types.Transport {
+  private toRadioCharacteristic: BluetoothRemoteGATTCharacteristic;
+  private fromRadioCharacteristic: BluetoothRemoteGATTCharacteristic;
+  
+  static ServiceUuid = "6ba1b218-15a8-461f-9fa8-5dcae273eafd";
+  static ToRadioUuid = "f75c76d2-129e-4dad-a1dd-7866124401e7";
+  static FromRadioUuid = "2c55e69e-4993-11ed-b878-0242ac120002";
+}
+```
+
+**Connection Process:**
+1. Request Bluetooth device with Meshtastic service UUID
+2. Connect to GATT server and discover characteristics  
+3. Set up read/write streams for bidirectional communication
+4. Handle notifications for incoming data
+
+**Web Serial Transport (`packages/transport-web-serial/src/transport.ts`):**
+
+```typescript
+export class TransportWebSerial implements Types.Transport {
+  constructor(connection: SerialPort) {
+    this._toDevice = Utils.toDeviceStream.writable;
+    this._fromDevice = connection.readable.pipeThrough(
+      Utils.fromDeviceStream(),
+    );
+  }
+}
+```
+
+**Serial Communication:**
+- Uses Web Serial API for direct USB/UART connection
+- Configurable baud rate (default 115200)
+- Stream-based communication with automatic framing
+
+### Event-Driven Architecture
+
+#### Subscription System (`packages/web/src/core/subscriptions.ts`)
+
+The subscription system connects device events to application state updates.
+
+```typescript
+export const subscribeAll = (
+  device: Device,
+  connection: MeshDevice,
+  messageStore: MessageStore,
+) => {
+  // Device metadata updates
+  connection.events.onDeviceMetadataPacket.subscribe((metadataPacket) => {
+    device.addMetadata(metadataPacket.from, metadataPacket.data);
+  });
+
+  // Message handling
+  connection.events.onMessagePacket.subscribe((messagePacket) => {
+    const dto = new PacketToMessageDTO(messagePacket, myNodeNum);
+    const message = dto.toMessage();
+    messageStore.saveMessage(message);
+    
+    // Update unread counts
+    if (message.type === MessageType.Direct && message.to === myNodeNum) {
+      device.incrementUnread(messagePacket.from);
+    }
+  });
+}
+```
+
+**Event Types:**
+- **Device Status**: Connection state changes
+- **Configuration**: Device and module config updates
+- **Messages**: Incoming/outgoing message packets
+- **Node Information**: Network topology updates
+- **Telemetry**: Device metrics and sensor data
+- **Position**: GPS location updates
+- **Routing**: Network routing information
+
+### User Interface Components
+
+#### Messaging Interface (`packages/web/src/pages/Messages.tsx`)
+
+The messaging page demonstrates the integration of state management with UI components.
+
+```typescript
+export const MessagesPage = () => {
+  const { channels, getNodes, connection } = useDevice();
+  const { getMessages, setMessageState } = useMessageStore();
+  const { type, chatId } = useParams({ from: messagesWithParamsRoute.id });
+
+  // Real-time message filtering and display
+  const filteredNodes = useCallback((): NodeInfoWithUnread[] => {
+    return getNodes((node: Protobuf.Mesh.NodeInfo) => {
+      const longName = node.user?.longName?.toLowerCase() ?? "";
+      return longName.includes(deferredSearch.toLowerCase());
+    }).map((node) => ({
+      ...node,
+      unreadCount: getUnreadCount(node.num),
+    }));
+  }, [getNodes, deferredSearch, getUnreadCount]);
+}
+```
+
+**Features:**
+- **Type-safe Routing**: URL parameters validated with Zod schemas
+- **Real-time Updates**: Automatic re-rendering on message store changes
+- **Search Functionality**: Deferred search with performance optimization
+- **Unread Tracking**: Per-conversation unread message counts
+
+#### Channel Chat Component (`packages/web/src/components/PageComponents/Messages/ChannelChat.tsx`)
+
+```typescript
+export const ChannelChat = ({ messages = [] }: ChannelChatProps) => {
+  if (!messages?.length) {
+    return <EmptyState />;
+  }
+
+  return (
+    <ul className="flex flex-col-reverse flex-grow overflow-y-auto px-3 py-2">
+      {messages?.map((message) => (
+        <MessageItem
+          key={message.messageId ?? `${message.from}-${message.date}`}
+          message={message}
+        />
+      ))}
+    </ul>
+  );
+};
+```
+
+**Design Patterns:**
+- **Conditional Rendering**: Empty state handling
+- **Performance Optimization**: Reverse flex layout for chat history
+- **Key Management**: Fallback keys for messages without IDs
+
+### Data Transfer Objects (DTOs)
+
+#### PacketToMessageDTO (`packages/web/src/core/dto/PacketToMessageDTO.ts`)
+
+Transforms raw protocol buffer packets into application message objects.
+
+```typescript
+class PacketToMessageDTO {
+  constructor(
+    private packet: Types.PacketMetadata<Protobuf.Mesh.Data>,
+    private myNodeNum: number,
+  ) {}
+
+  toMessage(): Message {
+    const isFromMe = this.packet.from === this.myNodeNum;
+    const messageType = this.determineMessageType();
+    
+    return {
+      id: this.generateMessageId(),
+      from: this.packet.from,
+      to: this.packet.to,
+      type: messageType,
+      payload: this.extractPayload(),
+      timestamp: this.packet.rxTime,
+      state: isFromMe ? MessageState.Ack : MessageState.Waiting,
+    };
+  }
+}
+```
+
+### Configuration Management
+
+The application handles complex device configuration through a working/committed pattern:
+
+```typescript
+// Working configurations are temporary changes
+setWorkingConfig: (config: Protobuf.Config.Config) => {
+  const existingIndex = state.workingConfig.findIndex(
+    (c) => c.payloadVariant.case === config.payloadVariant.case,
+  );
+  
+  if (existingIndex !== -1) {
+    state.workingConfig[existingIndex] = config;
+  } else {
+    state.workingConfig.push(config);
+  }
+};
+
+// Effective configuration combines working and committed
+getEffectiveConfig<K extends ValidConfigType>(
+  payloadVariant: K,
+): Protobuf.LocalOnly.LocalConfig[K] | undefined {
+  return this.getWorkingConfig(payloadVariant) ?? this.config[payloadVariant];
+}
+```
+
+This pattern allows users to make multiple configuration changes and commit them atomically.
+
+### Error Handling and Validation
+
+The application implements comprehensive error handling:
+
+```typescript
+// Form validation with Zod schemas
+const messageSchema = z.object({
+  text: z.string().min(1).max(200),
+  channel: z.number().int().min(0),
+});
+
+// Store-level error management
+addError: (field: string, message: string) => {
+  set(produce<AppState>((draft) => {
+    draft.errors = [
+      ...draft.errors.filter((e) => e.field !== field),
+      { field, message },
+    ];
+  }));
+};
+```
+
+### Performance Optimizations
+
+**React Optimizations:**
+- `useDeferredValue` for search functionality
+- `useMemo` for expensive computations
+- `useCallback` for stable function references
+- Component memoization for frequently updated components
+
+**State Management Optimizations:**
+- Immer for efficient immutable updates
+- Map-based storage for O(1) lookups
+- Selective subscriptions to minimize re-renders
+
+---
+
+## Setup, Development, and Deployment
+
+### Prerequisites
+
+**Required Software:**
+- **Node.js**: Version 18.0 or higher
+- **pnpm**: Package manager (install from [pnpm.io](https://pnpm.io/))
+- **Git**: Version control system
+- **Modern Browser**: Chrome/Firefox/Safari with Web Bluetooth/Serial support
+
+**Development Environment:**
+- **VS Code**: Recommended editor with TypeScript support
+- **Chrome DevTools**: For debugging Web APIs
+- **Meshtastic Device**: Physical device for testing (optional)
+
+### Development Setup
+
+#### 1. Repository Setup
+
+```bash
+# Clone the repository
+git clone https://github.com/meshtastic/web.git
+cd web
+
+# Install dependencies for all packages
+pnpm install
+```
+
+#### 2. Development Server
+
+```bash
+# Navigate to web package
+cd packages/web
+
+# Start development server
+pnpm run dev
+```
+
+The development server will start on `http://localhost:3000` with:
+- Hot module replacement for instant updates
+- TypeScript type checking
+- Automatic browser refresh
+- Source maps for debugging
+
+#### 3. Available Scripts
+
+**Root Level Scripts:**
+```bash
+# Format code with Biome
+pnpm run format:fix
+
+# Lint code with Biome
+pnpm run lint:fix
+
+# Run all package builds
+pnpm run build:all
+
+# Run tests
+pnpm test
+```
+
+**Web Package Scripts:**
+```bash
+# Development server
+pnpm run dev
+
+# Production build
+pnpm run build
+
+# Preview production build
+pnpm run preview
+
+# Type checking
+pnpm run ts:check
+
+# Generate routes
+pnpm run generate:routes
+```
+
+### Environment Configuration
+
+#### Environment Variables
+
+Create `.env` files for environment-specific configuration:
+
+```bash
+# .env.local (local development)
+VITE_COOKIEYES_CLIENT_ID=your_cookie_consent_id
+VITE_IS_TEST=false
+
+# .env.production (production build)
+VITE_COOKIEYES_CLIENT_ID=production_cookie_id
+```
+
+#### Vite Configuration (`packages/web/vite.config.ts`)
+
+```typescript
+export default defineConfig(({ mode }) => {
+  const env = loadEnv(mode, process.cwd());
+  
+  return {
+    plugins: [react(), tailwindcss()],
+    define: {
+      "import.meta.env.VITE_COMMIT_HASH": JSON.stringify(hash),
+      "import.meta.env.VITE_VERSION": JSON.stringify(version),
+    },
+    resolve: {
+      alias: {
+        "@app": path.resolve(process.cwd(), "./src"),
+        "@components": path.resolve(process.cwd(), "./src/components"),
+        "@core": path.resolve(process.cwd(), "./src/core"),
+      },
+    },
+  };
+});
+```
+
+### Testing
+
+#### Test Configuration
+
+The project uses Vitest for modern, fast testing:
+
+```typescript
+// vitest.config.ts
+export default defineConfig({
+  test: {
+    environment: 'happy-dom',
+    setupFiles: ['./src/tests/setup.ts'],
+    globals: true,
+  },
+});
+```
+
+#### Running Tests
+
+```bash
+# Run all tests
+pnpm test
+
+# Watch mode
+pnpm test --watch
+
+# Coverage report
+pnpm test --coverage
+```
+
+#### Test Structure
+
+```typescript
+// Example component test
+import { render, screen } from '@testing-library/react';
+import { MessageItem } from './MessageItem';
+
+describe('MessageItem', () => {
+  it('renders message content', () => {
+    const message = {
+      id: '1',
+      text: 'Hello world',
+      from: 123,
+      timestamp: Date.now(),
+    };
+    
+    render(<MessageItem message={message} />);
+    expect(screen.getByText('Hello world')).toBeInTheDocument();
+  });
+});
+```
+
+### Building for Production
+
+#### Production Build
+
+```bash
+# Build the application
+pnpm run build
+
+# The build output will be in packages/web/dist/
+```
+
+#### Build Optimization
+
+The production build includes:
+- **Code Splitting**: Automatic chunk splitting for optimal loading
+- **Tree Shaking**: Removal of unused code
+- **Minification**: Compressed JavaScript and CSS
+- **Asset Optimization**: Compressed images and fonts
+- **Source Maps**: For production debugging
+
+#### Build Analysis
+
+```bash
+# Analyze bundle size
+BUNDLE_ANALYZE=true pnpm run build
+```
+
+### Deployment Options
+
+#### Self-Hosting with Docker
+
+**Using Pre-built Images:**
+```bash
+# Latest stable release
+docker run -d -p 8080:8080 --restart always --name Meshtastic-Web \
+  ghcr.io/meshtastic/web
+
+# Nightly builds (experimental)
+docker run -d -p 8080:8080 --restart always --name Meshtastic-Web \
+  ghcr.io/meshtastic/web:nightly
+```
+
+**Custom Docker Build:**
+```dockerfile
+# packages/web/infra/Containerfile
+FROM nginx:1.27-alpine
+
+COPY dist/ /usr/share/nginx/html/
+COPY infra/nginx.conf /etc/nginx/nginx.conf
+
+EXPOSE 8080
+CMD ["nginx", "-g", "daemon off;"]
+```
+
+#### Static Hosting
+
+The application can be deployed to any static hosting service:
+
+**Vercel (Recommended):**
+- Automatic deployments from GitHub
+- Preview deployments for pull requests
+- Edge network for global distribution
+
+**Other Options:**
+- **Netlify**: Simple drag-and-drop deployment
+- **GitHub Pages**: Free hosting for public repositories
+- **AWS S3 + CloudFront**: Scalable cloud hosting
+- **Local Web Server**: Any HTTP server for local networks
+
+#### Production Environment Setup
+
+**Nginx Configuration:**
+```nginx
+server {
+  listen 8080;
+  root /usr/share/nginx/html;
+  index index.html;
+  
+  # SPA routing support
+  location / {
+    try_files $uri $uri/ /index.html;
+  }
+  
+  # Security headers
+  add_header X-Content-Type-Options nosniff;
+  add_header X-Frame-Options DENY;
+  add_header Cross-Origin-Opener-Policy same-origin;
+}
+```
+
+### Troubleshooting
+
+#### Common Development Issues
+
+**Port Already in Use:**
+```bash
+# Kill process on port 3000
+npx kill-port 3000
+
+# Or use different port
+pnpm run dev --port 3001
+```
+
+**TypeScript Errors:**
+```bash
+# Clear TypeScript cache
+rm -rf node_modules/.cache
+pnpm install
+
+# Check types manually
+pnpm run ts:check
+```
+
+**Build Failures:**
+```bash
+# Clear build cache
+rm -rf dist
+pnpm run build
+
+# Check for memory issues
+NODE_OPTIONS="--max-old-space-size=4096" pnpm run build
+```
+
+#### Browser Compatibility
+
+**Web Bluetooth Requirements:**
+- Chrome 56+ or Edge 79+
+- HTTPS connection (except localhost)
+- User gesture required for connection
+
+**Web Serial Requirements:**
+- Chrome 89+ or Edge 89+
+- HTTPS connection (except localhost)
+- User gesture required for port selection
+
+#### Device Connection Issues
+
+**Bluetooth Connection:**
+1. Ensure device is in pairing mode
+2. Check browser permissions
+3. Verify HTTPS connection
+4. Clear browser cache if needed
+
+**Serial Connection:**
+1. Install device drivers if required
+2. Check port permissions on Linux
+3. Close other applications using the port
+4. Verify baud rate settings
+
+---
+
+## Best Practices and Contributions
+
+### Coding Best Practices
+
+#### TypeScript Guidelines
+
+**Strict Type Safety:**
+```typescript
+// Use strict types, avoid 'any'
+interface MessageData {
+  text: string;
+  timestamp: number;
+  from: number;
+}
+
+// Use discriminated unions for variants
+type MessageType = 
+  | { type: 'text'; content: string }
+  | { type: 'position'; lat: number; lng: number };
+```
+
+**Generic Constraints:**
+```typescript
+// Constrain generics appropriately
+function getConfig<K extends ValidConfigType>(
+  key: K
+): ConfigMap[K] | undefined {
+  return configMap[key];
+}
+```
+
+#### React Component Patterns
+
+**Component Structure:**
+```typescript
+// Props interface with clear naming
+interface MessageItemProps {
+  message: Message;
+  isSelected?: boolean;
+  onSelect?: (id: string) => void;
+}
+
+// Functional component with proper typing
+export const MessageItem = ({ 
+  message, 
+  isSelected = false, 
+  onSelect 
+}: MessageItemProps) => {
+  // Component implementation
+};
+```
+
+**State Management:**
+```typescript
+// Use appropriate hooks for state
+const [searchTerm, setSearchTerm] = useState<string>("");
+const deferredSearch = useDeferredValue(searchTerm);
+
+// Memoize expensive computations
+const filteredItems = useMemo(() => 
+  items.filter(item => item.name.includes(deferredSearch)),
+  [items, deferredSearch]
+);
+```
+
+#### State Management Patterns
+
+**Zustand Store Structure:**
+```typescript
+interface StoreState {
+  // State properties
+  data: DataType[];
+  loading: boolean;
+  error: string | null;
+  
+  // Actions
+  setData: (data: DataType[]) => void;
+  setLoading: (loading: boolean) => void;
+  setError: (error: string | null) => void;
+}
+
+export const useStore = create<StoreState>()((set) => ({
+  data: [],
+  loading: false,
+  error: null,
+  
+  setData: (data) => set({ data }),
+  setLoading: (loading) => set({ loading }),
+  setError: (error) => set({ error }),
+}));
+```
+
+**Immer Updates:**
+```typescript
+// Use Immer for complex state updates
+setComplexState: (update: Partial<ComplexState>) => {
+  set(
+    produce<StoreState>((draft) => {
+      Object.assign(draft.complexState, update);
+    })
+  );
+}
+```
+
+### Code Quality Standards
+
+#### Biome Configuration
+
+The project uses Biome for consistent code formatting and linting:
+
+```json
+{
+  "formatter": {
+    "indentStyle": "space",
+    "indentWidth": 2,
+    "lineWidth": 80
+  },
+  "linter": {
+    "rules": {
+      "suspicious": {
+        "noExplicitAny": "error",
+        "noDebugger": "error"
+      },
+      "correctness": {
+        "noUnusedVariables": "error",
+        "noUnusedImports": "error"
+      }
+    }
+  }
+}
+```
+
+#### Git Workflow
+
+**Commit Message Format:**
+```
+type(scope): description
+
+feat(messaging): add message search functionality
+fix(bluetooth): resolve connection timeout issues
+docs(readme): update setup instructions
+refactor(stores): simplify state management
+```
+
+**Branch Naming:**
+- `feature/message-search`
+- `fix/bluetooth-timeout`
+- `refactor/store-cleanup`
+
+### Contributing Guidelines
+
+#### Development Workflow
+
+1. **Fork and Clone:**
+   ```bash
+   git clone https://github.com/yourusername/web.git
+   cd web
+   pnpm install
+   ```
+
+2. **Create Feature Branch:**
+   ```bash
+   git checkout -b feature/your-feature-name
+   ```
+
+3. **Development:**
+   - Write code following project standards
+   - Add tests for new functionality
+   - Update documentation as needed
+
+4. **Quality Checks:**
+   ```bash
+   pnpm run check:fix  # Format and lint
+   pnpm test           # Run tests
+   pnpm run ts:check   # Type checking
+   ```
+
+5. **Commit and Push:**
+   ```bash
+   git add .
+   git commit -m "feat(scope): description"
+   git push origin feature/your-feature-name
+   ```
+
+6. **Pull Request:**
+   - Create PR with clear description
+   - Include screenshots for UI changes
+   - Reference related issues
+   - Wait for review and CI checks
+
+#### Pull Request Process
+
+**Automatic Checks:**
+- **Preview Deployments**: Vercel generates preview URLs
+- **CI Pipeline**: Automated testing and building
+- **Code Review**: Maintainer review required
+
+**Deployment Flow:**
+1. **PR Merged** → **Staging** (`client-test.meshtastic.org`)
+2. **Staging Tested** → **Production** (`client.meshtastic.org`)
+
+#### Contribution Areas
+
+**High-Impact Contributions:**
+- **New Transport Methods**: Additional connection types
+- **UI/UX Improvements**: Better user experience
+- **Performance Optimizations**: Faster loading and rendering
+- **Accessibility**: Screen reader and keyboard navigation support
+- **Internationalization**: Additional language translations
+
+**Documentation Contributions:**
+- **API Documentation**: Document component interfaces
+- **User Guides**: Help users understand features
+- **Developer Guides**: Assist new contributors
+- **Code Examples**: Demonstrate usage patterns
+
+#### Issue Management
+
+**Bug Reports:**
+- Clear reproduction steps
+- Browser and device information
+- Console errors and logs
+- Expected vs actual behavior
+
+**Feature Requests:**
+- Use case description
+- Proposed implementation approach
+- Consideration of existing alternatives
+- Impact assessment
+
+### Security Considerations
+
+#### Content Security Policy
+
+The application implements strict CSP headers:
+
+```typescript
+const CONTENT_SECURITY_POLICY =
+  "script-src 'self' 'unsafe-inline' https://cdn.jsdelivr.net; " +
+  "style-src 'self' 'unsafe-inline' data:; " +
+  "img-src 'self' data:; " +
+  "worker-src 'self' blob:; " +
+  "object-src 'none';";
+```
+
+#### Cross-Origin Policies
+
+```typescript
+server: {
+  headers: {
+    "Cross-Origin-Opener-Policy": "same-origin",
+    "Cross-Origin-Embedder-Policy": "credentialless",
+    "X-Content-Type-Options": "nosniff",
+    "Referrer-Policy": "strict-origin-when-cross-origin",
+  },
+}
+```
+
+#### Data Handling
+
+- **Local Storage**: Sensitive data encrypted before storage
+- **Message Persistence**: Optional with user consent
+- **Device Keys**: Secure key generation and storage
+- **Network Communication**: End-to-end encryption via Meshtastic protocol
+
+### Performance Guidelines
+
+#### Bundle Optimization
+
+**Code Splitting:**
+```typescript
+// Lazy load heavy components
+const MapPage = lazy(() => import('./pages/Map'));
+
+// Route-based splitting
+const router = createRouter({
+  routes: [
+    { path: '/map', component: MapPage },
+  ],
+});
+```
+
+**Tree Shaking:**
+```typescript
+// Import only needed functions
+import { debounce } from 'lodash-es';
+
+// Avoid default imports from large libraries
+import debounce from 'lodash/debounce';
+```
+
+#### Runtime Performance
+
+**React Optimization:**
+```typescript
+// Memoize expensive computations
+const expensiveValue = useMemo(() => {
+  return heavyComputation(data);
+}, [data]);
+
+// Stable function references
+const handleClick = useCallback((id: string) => {
+  onItemClick(id);
+}, [onItemClick]);
+```
+
+**State Updates:**
+```typescript
+// Batch state updates
+const updateMultipleValues = () => {
+  startTransition(() => {
+    setValue1(newValue1);
+    setValue2(newValue2);
+    setValue3(newValue3);
+  });
+};
+```
+
+---
+
+## Appendix
+
+### Glossary
+
+**Bluetooth Low Energy (BLE)**: Low-power wireless communication protocol used by Meshtastic devices
+
+**Channel**: Communication group within a mesh network, similar to a radio frequency or chat room
+
+**DTO (Data Transfer Object)**: Object that carries data between processes, used for transforming protocol buffers to application objects
+
+**GATT (Generic Attribute Profile)**: Bluetooth protocol for communication between BLE devices
+
+**Immer**: Library for creating immutable state updates using mutable syntax
+
+**LoRa (Long Range)**: Low-power, long-range wireless communication technology used by Meshtastic
+
+**Mesh Network**: Decentralized network where nodes communicate directly with each other
+
+**Node**: Individual device in the mesh network
+
+**Protocol Buffers (protobuf)**: Language-neutral data serialization format used by Meshtastic
+
+**TanStack Router**: Type-safe routing library for React applications
+
+**Transport Layer**: Abstraction layer for different device communication methods
+
+**Waypoint**: Geographic point of interest that can be shared across the mesh network
+
+**Web Bluetooth API**: Browser API for communicating with Bluetooth devices
+
+**Web Serial API**: Browser API for communicating with serial devices
+
+**Zustand**: Lightweight state management library for React
+
+### External Resources
+
+**Meshtastic Documentation:**
+- [Official Meshtastic Documentation](https://meshtastic.org/docs/)
+- [Meshtastic GitHub Organization](https://github.com/meshtastic)
+- [Protocol Buffer Definitions](https://github.com/meshtastic/protobufs)
+
+**Technology Documentation:**
+- [React Documentation](https://react.dev/)
+- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
+- [Vite Documentation](https://vitejs.dev/)
+- [Tailwind CSS Documentation](https://tailwindcss.com/)
+- [Zustand Documentation](https://github.com/pmndrs/zustand)
+
+**Web API References:**
+- [Web Bluetooth API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API)
+- [Web Serial API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API)
+- [MapLibre GL JS](https://maplibre.org/)
+
+### Architecture Diagrams
+
+#### Component Hierarchy
+
+```mermaid
+graph TD
+    App[App.tsx]
+    App --> Router[TanStack Router]
+    App --> DeviceWrapper[DeviceWrapper]
+    
+    Router --> Dashboard[Dashboard Page]
+    Router --> Messages[Messages Page]
+    Router --> Map[Map Page]
+    Router --> Config[Config Page]
+    Router --> Nodes[Nodes Page]
+    
+    Messages --> Sidebar[Sidebar]
+    Messages --> ChannelChat[ChannelChat]
+    Messages --> MessageInput[MessageInput]
+    
+    ChannelChat --> MessageItem[MessageItem]
+    
+    Map --> BaseMap[BaseMap Component]
+    Map --> NodeMarkers[Node Markers]
+    Map --> FilterControl[Filter Control]
+    
+    DeviceWrapper --> DeviceContext[Device Context]
+```
+
+#### Data Flow Diagram
+
+```mermaid
+sequenceDiagram
+    participant User
+    participant UI
+    participant Store
+    participant MeshDevice
+    participant Transport
+    participant Device
+    
+    User->>UI: Send Message
+    UI->>Store: Dispatch Action
+    Store->>MeshDevice: Send Text
+    MeshDevice->>Transport: Write Packet
+    Transport->>Device: Bluetooth/Serial
+    
+    Device->>Transport: Response Packet
+    Transport->>MeshDevice: Read Stream
+    MeshDevice->>Store: Event Emission
+    Store->>UI: State Update
+    UI->>User: Message Delivered
+```
+
+### API Endpoints (HTTP Transport)
+
+When using HTTP transport, the web client communicates with these endpoints:
+
+```typescript
+// Device information
+GET /api/v1/device/info
+GET /api/v1/device/hardware
+
+// Configuration
+GET /api/v1/config
+POST /api/v1/config
+GET /api/v1/moduleconfig
+POST /api/v1/moduleconfig
+
+// Messaging
+GET /api/v1/messages
+POST /api/v1/messages
+WebSocket /api/v1/stream
+
+// Network topology
+GET /api/v1/nodes
+GET /api/v1/channels
+```
+
+### Troubleshooting Guide
+
+#### Common Issues and Solutions
+
+**Issue**: Web Bluetooth not working
+**Solution**: 
+- Ensure HTTPS connection (required for Web Bluetooth)
+- Check browser compatibility (Chrome 56+)
+- Verify device is in pairing mode
+- Clear browser cache and cookies
+
+**Issue**: TypeScript compilation errors
+**Solution**:
+- Run `pnpm run ts:check` for detailed errors
+- Ensure all dependencies are installed
+- Check for conflicting type definitions
+- Restart TypeScript language server
+
+**Issue**: Build failures
+**Solution**:
+- Clear build cache: `rm -rf dist node_modules/.cache`
+- Increase memory limit: `NODE_OPTIONS="--max-old-space-size=4096"`
+- Check for circular dependencies
+- Verify all imports are correct
+
+**Issue**: Development server not hot reloading
+**Solution**:
+- Restart development server
+- Check file watchers limit on Linux: `echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf`
+- Verify file extensions are correct (.tsx, .ts)
+
+This documentation provides a comprehensive guide to understanding, developing, and contributing to the Meshtastic Web project. The modular architecture, modern technology stack, and well-defined patterns make it an excellent foundation for mesh networking applications.
EOF
)
