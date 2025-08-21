# Meshtastic Web Frontend - Complete Developer Guide

## Table of Contents

1. [Frontend Technologies](#1-frontend-technologies)
2. [Frontend Structure and Rendering](#2-frontend-structure-and-rendering)
3. [Storage Layer Integration](#3-storage-layer-integration)
4. [Application-Layer Interaction with Mesh Devices](#4-application-layer-interaction-with-mesh-devices)
5. [Subscription Mechanism](#5-subscription-mechanism)
6. [Configuration Management](#6-configuration-management)
7. [Extending Functionality](#7-extending-functionality)

---

## 1. Frontend Technologies

### 1.1 Core Framework Stack

The Meshtastic web frontend is built on modern React with TypeScript, providing a robust foundation for mesh networking applications.

#### React 19.1.0 - Core UI Framework
**Role**: Primary UI framework for component-based architecture
**Core Principles**:
- **Component Composition**: Build complex UIs from simple, reusable components
- **Declarative Rendering**: Describe what the UI should look like for any given state
- **Virtual DOM**: Efficient updates through reconciliation
- **Hooks**: Functional programming patterns for state and lifecycle management

**Best Practices**:
```typescript
// ✅ Good: Functional component with proper TypeScript
interface MessageItemProps {
  message: Message;
  isSelected?: boolean;
}

export const MessageItem = ({ message, isSelected = false }: MessageItemProps) => {
  const [isExpanded, setIsExpanded] = useState(false);
  
  return (
    <div className={cn("message-item", { selected: isSelected })}>
      {message.text}
    </div>
  );
};

// ❌ Avoid: Class components, any types, inline styles
```

#### TypeScript 5.8.3 - Type Safety
**Role**: Provides static type checking and enhanced developer experience
**Core Principles**:
- **Strict Type Checking**: Catch errors at compile time
- **Interface Definitions**: Clear contracts between components
- **Generic Programming**: Reusable type-safe code
- **Discriminated Unions**: Type-safe state management

**Best Practices**:
```typescript
// ✅ Good: Strict interfaces and union types
interface DeviceState {
  status: DeviceStatusEnum;
  connection?: MeshDevice;
  lastSeen: Date;
}

type MessageType = 'direct' | 'broadcast';

// ✅ Good: Generic constraints
function getConfig<K extends ValidConfigType>(
  key: K
): LocalConfig[K] | undefined {
  return config[key];
}

// ❌ Avoid: any, loose types, optional everything
```

### 1.2 State Management

#### Zustand 5.0.6 - Lightweight State Management
**Role**: Manages application state with minimal boilerplate
**Core Principles**:
- **Simple API**: Easy to understand and use
- **TypeScript First**: Excellent type inference
- **No Providers**: Direct store access
- **Immutable Updates**: Predictable state changes

**Implementation Pattern**:
```typescript
interface AppState {
  selectedDevice: number;
  devices: Device[];
  
  // Actions
  setSelectedDevice: (id: number) => void;
  addDevice: (device: Device) => void;
}

export const useAppStore = create<AppState>()((set, get) => ({
  selectedDevice: 0,
  devices: [],
  
  setSelectedDevice: (id) => set({ selectedDevice: id }),
  addDevice: (device) => set(state => ({ 
    devices: [...state.devices, device] 
  })),
}));
```

#### Immer 10.1.1 - Immutable Updates
**Role**: Enables mutable syntax for immutable state updates
**Core Principles**:
- **Draft State**: Work with mutable drafts
- **Automatic Immutability**: Produces immutable results
- **Performance**: Structural sharing for efficiency

**Usage Pattern**:
```typescript
// Complex state updates with Immer
setWorkingConfig: (config: Config) => {
  set(
    produce<DeviceState>((draft) => {
      const existingIndex = draft.workingConfig.findIndex(
        (c) => c.payloadVariant.case === config.payloadVariant.case
      );
      
      if (existingIndex !== -1) {
        draft.workingConfig[existingIndex] = config;
      } else {
        draft.workingConfig.push(config);
      }
    })
  );
}
```

### 1.3 Routing and Navigation

#### TanStack Router 1.127.9 - Type-Safe Routing
**Role**: Handles application navigation with full TypeScript support
**Core Principles**:
- **Type Safety**: Compile-time route validation
- **Nested Routing**: Hierarchical route structure
- **Search Params**: Type-safe URL parameters
- **Route Guards**: Authentication and validation

**Route Definition Pattern**:
```typescript
// Type-safe route with parameter validation
export const messagesWithParamsRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: "/messages/$type/$chatId",
  component: MessagesPage,
  parseParams: (params) => ({
    type: z.enum(["direct", "broadcast"]).parse(params.type),
    chatId: z.coerce.number().int().min(0).parse(params.chatId),
  }),
});

// Usage in components
const { type, chatId } = useParams({ from: messagesWithParamsRoute.id });
const navigate = useNavigate();

const navigateToChat = useCallback((type: MessageType, id: string) => {
  navigate({ to: `/messages/${type}/${id}` });
}, [navigate]);
```

### 1.4 UI Component Libraries

#### Radix UI - Headless Components
**Role**: Provides accessible, unstyled UI primitives
**Components Used**:
- Dialog, Dropdown, Select, Slider, Toast, Toggle, Tooltip
- Accordion, Checkbox, Label, Menubar, Popover, Tabs

**Implementation Example**:
```typescript
import * as Dialog from "@radix-ui/react-dialog";

export const SettingsDialog = ({ open, onOpenChange }) => (
  <Dialog.Root open={open} onOpenChange={onOpenChange}>
    <Dialog.Portal>
      <Dialog.Overlay className="fixed inset-0 bg-black/50" />
      <Dialog.Content className="fixed top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2">
        <Dialog.Title>Device Settings</Dialog.Title>
        {/* Content */}
      </Dialog.Content>
    </Dialog.Portal>
  </Dialog.Root>
);
```

#### Tailwind CSS 4.1.11 - Utility-First Styling
**Role**: Provides utility classes for rapid UI development
**Core Principles**:
- **Utility Classes**: Small, single-purpose classes
- **Responsive Design**: Mobile-first approach
- **Consistent Design System**: Predefined spacing, colors, typography
- **Just-in-Time**: Only includes used styles

**Usage Patterns**:
```typescript
// ✅ Good: Semantic class combinations
<div className="flex flex-col space-y-4 p-6 bg-white rounded-lg shadow-md">
  <h2 className="text-xl font-semibold text-gray-900">Messages</h2>
  <div className="flex-1 overflow-y-auto">
    {/* Content */}
  </div>
</div>

// ✅ Good: Conditional classes with cn utility
<button 
  className={cn(
    "px-4 py-2 rounded-md transition-colors",
    isActive ? "bg-blue-500 text-white" : "bg-gray-200 text-gray-700"
  )}
>
  Send Message
</button>
```

### 1.5 Build Tools and Development

#### Vite 7.0.4 - Modern Build Tool
**Role**: Fast development server and production builds
**Features**:
- **Hot Module Replacement**: Instant updates during development
- **ES Modules**: Native module support
- **Plugin Ecosystem**: React, TypeScript, Tailwind integration
- **Optimized Builds**: Code splitting and tree shaking

**Configuration Highlights**:
```typescript
// vite.config.ts
export default defineConfig({
  plugins: [react(), tailwindcss()],
  resolve: {
    alias: {
      "@app": path.resolve("./src"),
      "@components": path.resolve("./src/components"),
      "@core": path.resolve("./src/core"),
    },
  },
  server: {
    headers: {
      "Cross-Origin-Opener-Policy": "same-origin",
      "Cross-Origin-Embedder-Policy": "credentialless",
    },
  },
});
```

#### Biome 2.0.6 - Code Quality
**Role**: Modern linter and formatter replacing ESLint/Prettier
**Benefits**:
- **Fast Performance**: Rust-based tooling
- **Unified Tool**: Linting and formatting in one
- **TypeScript Native**: Built-in TypeScript support

---

## 2. Frontend Structure and Rendering

### 2.1 Application Architecture

The Meshtastic web frontend follows a layered architecture with clear separation of concerns:

```
┌─────────────────────────────────────┐
│           UI Layer (React)          │
├─────────────────────────────────────┤
│         State Layer (Zustand)       │
├─────────────────────────────────────┤
│       Business Logic (Core)         │
├─────────────────────────────────────┤
│      Transport Layer (WebAPIs)      │
├─────────────────────────────────────┤
│        Device Layer (Hardware)      │
└─────────────────────────────────────┘
```

### 2.2 Component Organization

#### Directory Structure
```
src/components/
├── UI/                    # Base UI components (buttons, inputs, etc.)
├── generic/               # Reusable generic components
├── PageComponents/        # Page-specific components
│   ├── Messages/         # Messaging interface components
│   ├── Map/              # Mapping components
│   ├── Config/           # Configuration components
│   └── Connect/          # Connection components
├── Dialog/               # Modal dialogs
├── Form/                 # Form components
└── CommandPalette/       # Command palette functionality
```

#### Component Hierarchy Example
```typescript
// Main App structure
<App>
  <ErrorBoundary>
    <DeviceWrapper>
      <SidebarProvider>
        <MapProvider>
          <Outlet /> {/* Route-based content */}
        </MapProvider>
      </SidebarProvider>
    </DeviceWrapper>
  </ErrorBoundary>
</App>

// Messages page structure
<MessagesPage>
  <PageLayout>
    <Sidebar>
      <SearchInput />
      <ChannelList />
      <DirectMessageList />
    </Sidebar>
    <MainContent>
      <ChannelChat messages={filteredMessages} />
      <MessageInput />
    </MainContent>
  </PageLayout>
</MessagesPage>
```

### 2.3 Rendering Process

#### Data Flow for Message Rendering
```typescript
// 1. Device receives packet
Device → Transport → MeshDevice

// 2. Packet processed and event emitted
MeshDevice → EventSystem → Subscription

// 3. State updated
Subscription → MessageStore.saveMessage()

// 4. Component re-renders
MessageStore → MessagesPage → ChannelChat → MessageItem
```

#### Real-Time Rendering Example
```typescript
export const MessagesPage = () => {
  const { getMessages } = useMessageStore();
  const { type, chatId } = useParams();
  
  // Automatic re-render when messages change
  const messages = useMemo(() => {
    return getMessages({
      type: type === 'direct' ? MessageType.Direct : MessageType.Broadcast,
      id: Number(chatId),
    });
  }, [getMessages, type, chatId]);

  return (
    <PageLayout>
      <ChannelChat messages={messages} />
    </PageLayout>
  );
};
```

#### Performance Optimizations
```typescript
// Deferred search for better performance
const [searchTerm, setSearchTerm] = useState("");
const deferredSearch = useDeferredValue(searchTerm);

// Memoized filtering
const filteredNodes = useMemo(() => {
  return nodes.filter(node => 
    node.user?.longName?.toLowerCase().includes(deferredSearch.toLowerCase())
  );
}, [nodes, deferredSearch]);

// Virtualization for large lists (when needed)
const VirtualizedMessageList = ({ messages }) => {
  return (
    <div className="flex flex-col-reverse overflow-y-auto">
      {messages.map(message => (
        <MessageItem key={message.id} message={message} />
      ))}
    </div>
  );
};
```

---

## 3. Storage Layer Integration

### 3.1 State Management Architecture

The Meshtastic web app uses a multi-store architecture with Zustand for different concerns:

```typescript
// Store structure
interface StoreArchitecture {
  appStore: AppState;        // Global UI state
  deviceStore: DeviceState;  // Device-specific state
  messageStore: MessageState; // Message history
  sidebarStore: SidebarState; // UI layout state
}
```

### 3.2 App Store - Global State

**Purpose**: Manages application-wide state like device selection, UI modals, and error handling.

```typescript
interface AppState {
  selectedDevice: number;           // Currently active device
  devices: { id: number; num: number }[]; // Available devices
  rasterSources: RasterSource[];    // Map layer configuration
  commandPaletteOpen: boolean;      // Command palette visibility
  connectDialogOpen: boolean;       // Connection dialog state
  nodeNumDetails: number;           // Selected node for details view
  errors: ErrorState[];            // Form validation errors
}

// Usage in components
const ConnectButton = () => {
  const { connectDialogOpen, setConnectDialogOpen } = useAppStore();
  
  return (
    <button onClick={() => setConnectDialogOpen(true)}>
      Connect Device
    </button>
  );
};
```

**Error Management Pattern**:
```typescript
// Centralized error handling
const FormComponent = () => {
  const { addError, removeError, hasFieldError, getErrorMessage } = useAppStore();
  
  const validateField = (field: string, value: string) => {
    if (!value.trim()) {
      addError(field, "Field is required");
      return false;
    }
    removeError(field);
    return true;
  };
  
  return (
    <div>
      <input 
        className={cn("input", hasFieldError("username") && "error")}
        onChange={(e) => validateField("username", e.target.value)}
      />
      {hasFieldError("username") && (
        <span className="error-message">{getErrorMessage("username")}</span>
      )}
    </div>
  );
};
```

### 3.3 Device Store - Device State Management

**Purpose**: Manages individual device state, configuration, and network topology.

```typescript
interface Device {
  id: number;
  status: DeviceStatusEnum;
  channels: Map<ChannelNumber, Channel>;
  config: LocalConfig;
  moduleConfig: LocalModuleConfig;
  workingConfig: Config[];          // Uncommitted changes
  workingModuleConfig: ModuleConfig[]; // Uncommitted changes
  nodesMap: Map<number, NodeInfo>;  // Network topology
  unreadCounts: Map<number, number>; // Per-conversation unread counts
  connection?: MeshDevice;          // Active connection
}
```

**Configuration Management Pattern**:
```typescript
// Working vs Committed configuration pattern
const ConfigEditor = () => {
  const { 
    getEffectiveConfig, 
    setWorkingConfig, 
    workingConfig,
    connection 
  } = useDevice();
  
  // Get current effective config (working || committed)
  const currentConfig = getEffectiveConfig('device');
  
  const handleConfigChange = (newConfig: DeviceConfig) => {
    // Store as working config (not yet committed)
    setWorkingConfig({
      payloadVariant: { case: 'device', value: newConfig }
    });
  };
  
  const commitChanges = async () => {
    // Send all working configs to device
    await Promise.all(
      workingConfig.map(config => connection?.setConfig(config))
    );
    await connection?.commitEditSettings();
  };
  
  return (
    <form>
      <DeviceConfigForm 
        config={currentConfig} 
        onChange={handleConfigChange} 
      />
      <button onClick={commitChanges}>Save Changes</button>
    </form>
  );
};
```

### 3.4 Message Store - Messaging State

**Purpose**: Manages message history, drafts, and conversation state.

```typescript
interface MessageStore {
  messages: {
    direct: Map<ConversationId, MessageLogMap>;    // Direct messages by conversation
    broadcast: Map<ChannelId, MessageLogMap>;      // Channel messages by channel
  };
  draft: Map<Destination, string>;                 // Message drafts
  activeChat: number;                              // Current conversation/channel
  chatType: MessageType;                           // Direct or broadcast
}
```

**Message Organization Pattern**:
```typescript
// Conversation ID generation for direct messages
export function getConversationId(node1: number, node2: number): string {
  return [node1, node2].sort((a, b) => a - b).join(":");
}

// Message retrieval with filtering
const ChatComponent = () => {
  const { getMessages } = useMessageStore();
  const { type, chatId } = useParams();
  
  const messages = useMemo(() => {
    return getMessages({
      type: type === 'direct' ? MessageType.Direct : MessageType.Broadcast,
      id: Number(chatId),
    }).sort((a, b) => a.date - b.date); // Chronological order
  }, [getMessages, type, chatId]);
  
  return (
    <div className="flex flex-col-reverse overflow-y-auto">
      {messages.map(message => (
        <MessageItem key={message.messageId} message={message} />
      ))}
    </div>
  );
};
```

### 3.5 Local Storage Integration

**Browser Storage Strategy**:
```typescript
// Draft persistence
const MessageInput = () => {
  const { getDraft, setDraft, clearDraft } = useMessageStore();
  const destination = useMemo(() => ({ 
    type: chatType, 
    id: chatId 
  }), [chatType, chatId]);
  
  const [text, setText] = useState(() => getDraft(destination));
  
  // Auto-save drafts
  useEffect(() => {
    const timeoutId = setTimeout(() => {
      if (text.trim()) {
        setDraft(destination, text);
      } else {
        clearDraft(destination);
      }
    }, 500);
    
    return () => clearTimeout(timeoutId);
  }, [text, destination, setDraft, clearDraft]);
  
  const sendMessage = () => {
    if (text.trim()) {
      connection?.sendText(text, destination);
      setText("");
      clearDraft(destination);
    }
  };
};
```

**IndexedDB for Large Data** (commented out but available):
```typescript
// Future implementation for persistent message storage
// import { storageWithMapSupport } from "../storage/indexDB.ts";

const useMessageStore = create<MessageStore>()(
  // persist(
  //   (set, get) => ({ /* store implementation */ }),
  //   {
  //     name: "message-storage",
  //     storage: storageWithMapSupport,
  //   }
  // )
  (set, get) => ({ /* current implementation */ })
);
```

---

## 4. Application-Layer Interaction with Mesh Devices

### 4.1 Transport Layer Architecture

The Meshtastic web app supports multiple transport methods through a unified interface:

```typescript
interface Transport {
  toDevice: WritableStream<Uint8Array>;     // Outgoing data stream
  fromDevice: ReadableStream<DeviceOutput>; // Incoming data stream
  disconnect(): Promise<void>;              // Cleanup method
}
```

### 4.2 Web Bluetooth Transport

**Implementation**: Uses Web Bluetooth API for wireless device communication.

```typescript
export class TransportWebBluetooth implements Transport {
  static ServiceUuid = "6ba1b218-15a8-461f-9fa8-5dcae273eafd";
  static ToRadioUuid = "f75c76d2-129e-4dad-a1dd-7866124401e7";
  static FromRadioUuid = "2c55e69e-4993-11ed-b878-0242ac120002";
  
  public static async create(): Promise<TransportWebBluetooth> {
    // Request device with Meshtastic service
    const device = await navigator.bluetooth.requestDevice({
      filters: [{ services: [TransportWebBluetooth.ServiceUuid] }],
    });
    
    return await TransportWebBluetooth.prepareConnection(device);
  }
  
  private static async prepareConnection(device: BluetoothDevice) {
    // Connect to GATT server
    const gattServer = await device.gatt?.connect();
    const service = await gattServer.getPrimaryService(this.ServiceUuid);
    
    // Get characteristics for bidirectional communication
    const toRadioCharacteristic = await service.getCharacteristic(this.ToRadioUuid);
    const fromRadioCharacteristic = await service.getCharacteristic(this.FromRadioUuid);
    
    return new TransportWebBluetooth(toRadioCharacteristic, fromRadioCharacteristic);
  }
}
```

**Usage in Application**:
```typescript
const ConnectBluetoothButton = () => {
  const { addDevice } = useDeviceStore();
  
  const connectBluetooth = async () => {
    try {
      const transport = await TransportWebBluetooth.create();
      const meshDevice = new MeshDevice(transport);
      
      // Add to device store
      addDevice({
        id: Date.now(),
        connection: meshDevice,
        transport: 'bluetooth'
      });
      
      // Start device configuration
      await meshDevice.configure();
    } catch (error) {
      console.error('Bluetooth connection failed:', error);
    }
  };
  
  return (
    <button onClick={connectBluetooth}>
      Connect via Bluetooth
    </button>
  );
};
```

### 4.3 Web Serial Transport

**Implementation**: Uses Web Serial API for USB/UART communication.

```typescript
export class TransportWebSerial implements Transport {
  public static async create(baudRate = 115200): Promise<TransportWebSerial> {
    const port = await navigator.serial.requestPort();
    await port.open({ baudRate });
    return new TransportWebSerial(port);
  }
  
  constructor(connection: SerialPort) {
    // Set up bidirectional streams
    this._toDevice = Utils.toDeviceStream.writable;
    this._fromDevice = connection.readable.pipeThrough(
      Utils.fromDeviceStream()
    );
    
    // Pipe outgoing data to serial port
    Utils.toDeviceStream.readable.pipeTo(connection.writable);
  }
}
```

### 4.4 HTTP Transport

**Implementation**: RESTful API communication for network-connected devices.

```typescript
// HTTP endpoints used by the transport
const API_ENDPOINTS = {
  deviceInfo: '/api/v1/device/info',
  config: '/api/v1/config',
  moduleConfig: '/api/v1/moduleconfig',
  messages: '/api/v1/messages',
  nodes: '/api/v1/nodes',
  stream: '/api/v1/stream', // WebSocket for real-time updates
};

// Usage example
const HttpConnectionManager = () => {
  const [deviceIp, setDeviceIp] = useState('');
  
  const connectHttp = async () => {
    const baseUrl = `http://${deviceIp}`;
    const transport = await TransportHttp.create(baseUrl);
    const meshDevice = new MeshDevice(transport);
    
    // Test connection
    const deviceInfo = await fetch(`${baseUrl}/api/v1/device/info`);
    if (deviceInfo.ok) {
      addDevice({ connection: meshDevice, transport: 'http' });
    }
  };
  
  return (
    <div>
      <input 
        placeholder="Device IP (e.g., 192.168.1.100)"
        value={deviceIp}
        onChange={(e) => setDeviceIp(e.target.value)}
      />
      <button onClick={connectHttp}>Connect via HTTP</button>
    </div>
  );
};
```

### 4.5 Protocol Buffer Communication

**Data Serialization**: All device communication uses Protocol Buffers for efficient, typed data exchange.

```typescript
import * as Protobuf from "@meshtastic/protobufs";

// Sending a text message
const sendTextMessage = async (text: string, destination: number) => {
  // Create message packet
  const messagePacket = create(Protobuf.Mesh.DataSchema, {
    portnum: Protobuf.PortNum.TEXT_MESSAGE_APP,
    payload: new TextEncoder().encode(text),
  });
  
  // Wrap in mesh packet
  const meshPacket = create(Protobuf.Mesh.MeshPacketSchema, {
    to: destination,
    decoded: messagePacket,
    wantAck: true,
    channel: currentChannel,
  });
  
  // Send via transport
  const serialized = toBinary(Protobuf.Mesh.ToRadioSchema, {
    payloadVariant: { case: 'packet', value: meshPacket }
  });
  
  await transport.toDevice.getWriter().write(serialized);
};
```

### 4.6 Real-Time Updates

**Stream Processing**: Continuous data processing from device streams.

```typescript
// Device stream setup in MeshDevice constructor
constructor(transport: Transport) {
  // Pipe incoming data through decoder
  this.transport.fromDevice.pipeTo(decodePacket(this));
  
  // Set up event subscriptions
  this.events.onMessagePacket.subscribe((packet) => {
    // Process incoming messages
    this.handleIncomingMessage(packet);
  });
  
  this.events.onNodeInfoPacket.subscribe((packet) => {
    // Update network topology
    this.updateNodeInfo(packet);
  });
}

// Real-time UI updates
const NodeList = () => {
  const { nodesMap } = useDevice();
  
  // Automatically re-renders when nodesMap changes
  const nodes = Array.from(nodesMap.values());
  
  return (
    <div>
      {nodes.map(node => (
        <NodeItem 
          key={node.num} 
          node={node}
          lastSeen={node.lastHeard}
        />
      ))}
    </div>
  );
};
```

---

## 5. Subscription Mechanism

### 5.1 Event-Driven Architecture

The Meshtastic web app uses a sophisticated event system to handle real-time updates from mesh devices.

```typescript
// Event system structure
class EventSystem {
  onDeviceStatus: Emitter<DeviceStatusEnum>;
  onMessagePacket: Emitter<PacketMetadata<string>>;
  onNodeInfoPacket: Emitter<PacketMetadata<NodeInfo>>;
  onConfigPacket: Emitter<PacketMetadata<Config>>;
  onPositionPacket: Emitter<PacketMetadata<Position>>;
  onTelemetryPacket: Emitter<PacketMetadata<Telemetry>>;
  // ... more event types
}
```

### 5.2 Subscription Setup

**Central Subscription Management**: All device events are subscribed to in a centralized location.

```typescript
// subscriptions.ts - Central event handling
export const subscribeAll = (
  device: Device,
  connection: MeshDevice,
  messageStore: MessageStore,
) => {
  let myNodeNum = 0;

  // Device metadata updates
  connection.events.onDeviceMetadataPacket.subscribe((metadataPacket) => {
    device.addMetadata(metadataPacket.from, metadataPacket.data);
  });

  // Message handling with DTO transformation
  connection.events.onMessagePacket.subscribe((messagePacket) => {
    const dto = new PacketToMessageDTO(messagePacket, myNodeNum);
    const message = dto.toMessage();
    messageStore.saveMessage(message);
    
    // Update unread counts
    if (message.type === MessageType.Direct && message.to === myNodeNum) {
      device.incrementUnread(messagePacket.from);
    }
  });

  // Node information updates
  connection.events.onNodeInfoPacket.subscribe((nodeInfo) => {
    const nodeWithUser = ensureDefaultUser(nodeInfo);
    device.addNodeInfo(nodeWithUser);
  });

  // Configuration updates
  connection.events.onConfigPacket.subscribe((config) => {
    device.setConfig(config);
  });
};
```

### 5.3 Custom Event Emitters

**Implementation**: Uses a simple event emitter pattern for type-safe subscriptions.

```typescript
// Simple event emitter from ste-simple-events
import { SimpleEventDispatcher } from 'ste-simple-events';

class EventSystem {
  public onMessagePacket = new SimpleEventDispatcher<PacketMetadata<string>>();
  public onDeviceStatus = new SimpleEventDispatcher<DeviceStatusEnum>();
  
  // Emit events when packets are processed
  emitMessagePacket(packet: PacketMetadata<string>) {
    this.onMessagePacket.dispatch(packet);
  }
}

// Component subscription example
const MessageNotifications = () => {
  const { connection } = useDevice();
  const [notifications, setNotifications] = useState<string[]>([]);
  
  useEffect(() => {
    if (!connection) return;
    
    // Subscribe to incoming messages
    const unsubscribe = connection.events.onMessagePacket.subscribe((packet) => {
      if (packet.from !== myNodeNum) {
        setNotifications(prev => [...prev, `New message from ${packet.from}`]);
        
        // Auto-remove notification after 5 seconds
        setTimeout(() => {
          setNotifications(prev => prev.slice(1));
        }, 5000);
      }
    });
    
    return unsubscribe; // Cleanup subscription
  }, [connection]);
  
  return (
    <div className="notification-container">
      {notifications.map((notification, index) => (
        <div key={index} className="notification-item">
          {notification}
        </div>
      ))}
    </div>
  );
};
```

### 5.4 Error Handling in Subscriptions

**Routing Error Management**: Special handling for network routing errors.

```typescript
// Error handling subscription
connection.events.onRoutingPacket.subscribe((routingPacket) => {
  if (routingPacket.data.variant.case === "errorReason") {
    switch (routingPacket.data.variant.value) {
      case Protobuf.Mesh.Routing_Error.NO_CHANNEL:
        device.setNodeError(
          routingPacket.from,
          "Channel key mismatch - refresh keys needed"
        );
        device.setDialogOpen("refreshKeys", true);
        break;
        
      case Protobuf.Mesh.Routing_Error.PKI_UNKNOWN_PUBKEY:
        device.setNodeError(
          routingPacket.from,
          "Unknown public key - refresh keys needed"
        );
        device.setDialogOpen("refreshKeys", true);
        break;
        
      case Protobuf.Mesh.Routing_Error.MAX_RETRANSMIT:
        console.error("Message failed after max retransmits");
        // Update message state to failed
        break;
    }
  }
});
```

---

## 6. Configuration Management

### 6.1 Configuration Architecture

The Meshtastic web app implements a sophisticated configuration system with working/committed states:

```typescript
// Configuration types
type ValidConfigType = Exclude<
  Config["payloadVariant"]["case"],
  "deviceUi" | "sessionkey" | undefined
>;

type ValidModuleConfigType = Exclude<
  ModuleConfig["payloadVariant"]["case"],
  undefined
>;

// Device configuration structure
interface Device {
  config: LocalConfig;                    // Committed configuration
  moduleConfig: LocalModuleConfig;        // Committed module config
  workingConfig: Config[];               // Pending changes
  workingModuleConfig: ModuleConfig[];   // Pending module changes
  pendingSettingsChanges: boolean;       // Has unsaved changes
}
```

### 6.2 Working Configuration Pattern

**Purpose**: Allows users to make multiple configuration changes and commit them atomically.

```typescript
// Configuration management methods
const useConfigManager = () => {
  const { 
    config, 
    workingConfig, 
    setWorkingConfig, 
    removeWorkingConfig,
    connection 
  } = useDevice();
  
  // Get effective config (working takes precedence over committed)
  const getEffectiveConfig = <K extends ValidConfigType>(
    payloadVariant: K
  ): LocalConfig[K] | undefined => {
    const workingVersion = workingConfig.find(
      c => c.payloadVariant.case === payloadVariant
    );
    return workingVersion?.payloadVariant.value ?? config[payloadVariant];
  };
  
  // Update working configuration
  const updateConfig = <K extends ValidConfigType>(
    type: K,
    newConfig: LocalConfig[K]
  ) => {
    setWorkingConfig({
      payloadVariant: { case: type, value: newConfig }
    });
  };
  
  // Commit all working changes
  const commitChanges = async () => {
    await Promise.all(
      workingConfig.map(config => connection?.setConfig(config))
    );
    await connection?.commitEditSettings();
    removeWorkingConfig(); // Clear working state
  };
  
  return { getEffectiveConfig, updateConfig, commitChanges };
};
```

### 6.3 Configuration UI Components

**Form Integration**: React Hook Form with Zod validation for configuration forms.

```typescript
// Device configuration form example
const DeviceConfigForm = () => {
  const { getEffectiveConfig, updateConfig } = useConfigManager();
  const deviceConfig = getEffectiveConfig('device');
  
  const form = useForm({
    resolver: zodResolver(deviceConfigSchema),
    defaultValues: deviceConfig,
  });
  
  const onSubmit = (data: DeviceConfig) => {
    updateConfig('device', data);
  };
  
  return (
    <form onSubmit={form.handleSubmit(onSubmit)}>
      <div className="space-y-4">
        <FormField
          control={form.control}
          name="role"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Device Role</FormLabel>
              <Select value={field.value} onValueChange={field.onChange}>
                <SelectTrigger>
                  <SelectValue placeholder="Select role" />
                </SelectTrigger>
                <SelectContent>
                  <SelectItem value="CLIENT">Client</SelectItem>
                  <SelectItem value="ROUTER">Router</SelectItem>
                  <SelectItem value="REPEATER">Repeater</SelectItem>
                </SelectContent>
              </Select>
            </FormItem>
          )}
        />
        
        <FormField
          control={form.control}
          name="serialEnabled"
          render={({ field }) => (
            <FormItem className="flex items-center space-x-2">
              <FormControl>
                <Switch
                  checked={field.value}
                  onCheckedChange={field.onChange}
                />
              </FormControl>
              <FormLabel>Enable Serial Console</FormLabel>
            </FormItem>
          )}
        />
      </div>
      
      <Button type="submit">Update Configuration</Button>
    </form>
  );
};
```

### 6.4 Channel Management

**Channel Configuration**: Specialized handling for communication channels.

```typescript
const ChannelManager = () => {
  const { channels, connection, addChannel } = useDevice();
  
  const createChannel = async (channelData: Partial<Channel>) => {
    const newChannel = create(Protobuf.Channel.ChannelSchema, {
      index: getNextAvailableIndex(),
      role: Channel_Role.PRIMARY,
      ...channelData,
    });
    
    // Send to device
    await connection?.setChannel(newChannel);
    
    // Update local state
    addChannel(newChannel);
  };
  
  const updateChannelSettings = async (index: number, settings: ChannelSettings) => {
    const channel = channels.get(index);
    if (!channel) return;
    
    const updatedChannel = {
      ...channel,
      settings: {
        ...channel.settings,
        ...settings,
      },
    };
    
    await connection?.setChannel(updatedChannel);
  };
  
  return (
    <div>
      <ChannelList channels={Array.from(channels.values())} />
      <CreateChannelForm onSubmit={createChannel} />
    </div>
  );
};
```

### 6.5 Configuration Validation

**Validation Strategy**: Multi-layer validation using Zod schemas.

```typescript
// Validation schemas
const deviceConfigSchema = z.object({
  role: z.nativeEnum(Config_DeviceConfig_Role),
  serialEnabled: z.boolean(),
  debugLogEnabled: z.boolean(),
  buttonGpio: z.number().min(0).max(39).optional(),
  buzzerGpio: z.number().min(0).max(39).optional(),
});

// Form validation integration
const ConfigForm = () => {
  const { hasFieldError, getErrorMessage, addError, removeError } = useAppStore();
  
  const validateAndSubmit = async (data: DeviceConfig) => {
    try {
      // Validate with schema
      const validatedData = deviceConfigSchema.parse(data);
      
      // Additional business logic validation
      if (validatedData.buttonGpio === validatedData.buzzerGpio) {
        addError('buzzerGpio', 'Button and buzzer cannot use the same GPIO');
        return;
      }
      
      removeError('buzzerGpio');
      await updateConfig('device', validatedData);
      
    } catch (error) {
      if (error instanceof z.ZodError) {
        error.errors.forEach(err => {
          addError(err.path.join('.'), err.message);
        });
      }
    }
  };
  
  return (
    <form onSubmit={handleSubmit(validateAndSubmit)}>
      {/* Form fields with error display */}
    </form>
  );
};
```

---

## 7. Extending Functionality

### 7.1 Creating Custom Alert System

**Example**: Implementing a pop-up alert system for channel messages instead of standard message display.

```typescript
// 1. Create alert store
interface AlertState {
  alerts: Alert[];
  addAlert: (alert: Omit<Alert, 'id' | 'timestamp'>) => void;
  removeAlert: (id: string) => void;
  clearAlerts: () => void;
}

const useAlertStore = create<AlertState>()((set) => ({
  alerts: [],
  
  addAlert: (alertData) => set(state => ({
    alerts: [...state.alerts, {
      ...alertData,
      id: crypto.randomUUID(),
      timestamp: Date.now(),
    }]
  })),
  
  removeAlert: (id) => set(state => ({
    alerts: state.alerts.filter(alert => alert.id !== id)
  })),
  
  clearAlerts: () => set({ alerts: [] }),
}));

// 2. Create alert component
const AlertPopup = ({ alert, onClose }: AlertPopupProps) => {
  useEffect(() => {
    const timer = setTimeout(() => onClose(), 5000);
    return () => clearTimeout(timer);
  }, [onClose]);
  
  return (
    <div className="fixed top-4 right-4 bg-red-500 text-white p-4 rounded-lg shadow-lg">
      <div className="flex items-center space-x-2">
        <AlertCircle className="h-5 w-5" />
        <div>
          <h4 className="font-semibold">{alert.title}</h4>
          <p className="text-sm">{alert.message}</p>
        </div>
        <button onClick={onClose} className="ml-auto">×</button>
      </div>
    </div>
  );
};

// 3. Integrate with subscription system
const AlertSubscription = () => {
  const { addAlert } = useAlertStore();
  const { connection } = useDevice();
  
  useEffect(() => {
    if (!connection) return;
    
    // Subscribe to specific message types for alerts
    const unsubscribe = connection.events.onMessagePacket.subscribe((packet) => {
      // Check if message is an alert (custom logic)
      if (packet.data.startsWith('ALERT:')) {
        addAlert({
          type: 'emergency',
          title: 'Emergency Alert',
          message: packet.data.replace('ALERT:', ''),
          from: packet.from,
          channel: packet.channel,
        });
      }
    });
    
    return unsubscribe;
  }, [connection, addAlert]);
};

// 4. Alert container component
const AlertContainer = () => {
  const { alerts, removeAlert } = useAlertStore();
  
  return (
    <div className="fixed top-4 right-4 space-y-2 z-50">
      {alerts.map(alert => (
        <AlertPopup
          key={alert.id}
          alert={alert}
          onClose={() => removeAlert(alert.id)}
        />
      ))}
    </div>
  );
};
```

### 7.2 Implementing Custom Message Types

**Example**: Adding support for custom message types with special handling.

```typescript
// 1. Extend message types
enum CustomMessageType {
  ALERT = 'alert',
  LOCATION_SHARE = 'location_share',
  FILE_TRANSFER = 'file_transfer',
}

interface CustomMessage extends Message {
  customType?: CustomMessageType;
  metadata?: Record<string, any>;
}

// 2. Custom DTO for extended messages
class ExtendedPacketToMessageDTO extends PacketToMessageDTO {
  toCustomMessage(): CustomMessage {
    const baseMessage = this.toMessage();
    
    // Parse custom message types
    let customType: CustomMessageType | undefined;
    let metadata: Record<string, any> = {};
    
    if (this.message.startsWith('ALERT:')) {
      customType = CustomMessageType.ALERT;
      metadata = { severity: 'high', alertText: this.message.slice(6) };
    } else if (this.message.startsWith('LOC:')) {
      customType = CustomMessageType.LOCATION_SHARE;
      const [lat, lng] = this.message.slice(4).split(',');
      metadata = { latitude: parseFloat(lat), longitude: parseFloat(lng) };
    }
    
    return {
      ...baseMessage,
      customType,
      metadata,
    };
  }
}

// 3. Custom message renderer
const CustomMessageItem = ({ message }: { message: CustomMessage }) => {
  if (message.customType === CustomMessageType.ALERT) {
    return (
      <div className="bg-red-100 border-l-4 border-red-500 p-4 my-2">
        <div className="flex items-center">
          <AlertCircle className="h-5 w-5 text-red-500 mr-2" />
          <div>
            <h4 className="text-red-800 font-semibold">Emergency Alert</h4>
            <p className="text-red-700">{message.metadata?.alertText}</p>
          </div>
        </div>
      </div>
    );
  }
  
  if (message.customType === CustomMessageType.LOCATION_SHARE) {
    return (
      <div className="bg-blue-100 border-l-4 border-blue-500 p-4 my-2">
        <div className="flex items-center">
          <MapPin className="h-5 w-5 text-blue-500 mr-2" />
          <div>
            <h4 className="text-blue-800 font-semibold">Location Shared</h4>
            <p className="text-blue-700">
              Lat: {message.metadata?.latitude}, Lng: {message.metadata?.longitude}
            </p>
            <button 
              onClick={() => openMap(message.metadata)}
              className="text-blue-600 underline text-sm"
            >
              View on Map
            </button>
          </div>
        </div>
      </div>
    );
  }
  
  // Default message rendering
  return <MessageItem message={message} />;
};
```

### 7.3 Adding New Transport Methods

**Example**: Adding WebRTC transport for peer-to-peer communication.

```typescript
// 1. Implement transport interface
class TransportWebRTC implements Transport {
  private _toDevice: WritableStream<Uint8Array>;
  private _fromDevice: ReadableStream<DeviceOutput>;
  private peerConnection: RTCPeerConnection;
  private dataChannel: RTCDataChannel;
  
  static async create(signalServerUrl: string): Promise<TransportWebRTC> {
    const transport = new TransportWebRTC();
    await transport.initialize(signalServerUrl);
    return transport;
  }
  
  private async initialize(signalServerUrl: string) {
    this.peerConnection = new RTCPeerConnection({
      iceServers: [{ urls: 'stun:stun.l.google.com:19302' }]
    });
    
    // Set up data channel
    this.dataChannel = this.peerConnection.createDataChannel('meshtastic', {
      ordered: true,
      maxRetransmits: 3
    });
    
    // Set up streams
    this.setupStreams();
    
    // Handle signaling
    await this.handleSignaling(signalServerUrl);
  }
  
  private setupStreams() {
    this._toDevice = new WritableStream({
      write: (chunk) => {
        if (this.dataChannel.readyState === 'open') {
          this.dataChannel.send(chunk);
        }
      }
    });
    
    this._fromDevice = new ReadableStream({
      start: (controller) => {
        this.dataChannel.onmessage = (event) => {
          controller.enqueue({
            type: 'packet',
            data: new Uint8Array(event.data)
          });
        };
      }
    });
  }
  
  get toDevice(): WritableStream<Uint8Array> {
    return this._toDevice;
  }
  
  get fromDevice(): ReadableStream<DeviceOutput> {
    return this._fromDevice;
  }
  
  async disconnect(): Promise<void> {
    this.dataChannel?.close();
    this.peerConnection?.close();
  }
}

// 2. Add to connection options
const ConnectionDialog = () => {
  const connectWebRTC = async () => {
    try {
      const transport = await TransportWebRTC.create('wss://signal.example.com');
      const meshDevice = new MeshDevice(transport);
      addDevice({ connection: meshDevice, transport: 'webrtc' });
    } catch (error) {
      console.error('WebRTC connection failed:', error);
    }
  };
  
  return (
    <div>
      <button onClick={connectWebRTC}>Connect via WebRTC</button>
    </div>
  );
};
```

### 7.4 Custom UI Components

**Example**: Creating a custom node status dashboard.

```typescript
// 1. Custom hook for node statistics
const useNodeStatistics = () => {
  const { nodesMap } = useDevice();
  
  return useMemo(() => {
    const nodes = Array.from(nodesMap.values());
    const now = Date.now();
    const fiveMinutesAgo = now - (5 * 60 * 1000);
    
    return {
      total: nodes.length,
      online: nodes.filter(node => 
        node.lastHeard && node.lastHeard > fiveMinutesAgo
      ).length,
      offline: nodes.filter(node => 
        !node.lastHeard || node.lastHeard <= fiveMinutesAgo
      ).length,
      byRole: nodes.reduce((acc, node) => {
        const role = node.user?.role || 'CLIENT';
        acc[role] = (acc[role] || 0) + 1;
        return acc;
      }, {} as Record<string, number>),
    };
  }, [nodesMap]);
};

// 2. Custom dashboard component
const NodeStatusDashboard = () => {
  const stats = useNodeStatistics();
  const { t } = useTranslation();
  
  return (
    <div className="grid grid-cols-2 md:grid-cols-4 gap-4 p-4">
      <StatCard
        title={t('dashboard.totalNodes')}
        value={stats.total}
        icon={<Network className="h-6 w-6" />}
        color="blue"
      />
      
      <StatCard
        title={t('dashboard.onlineNodes')}
        value={stats.online}
        icon={<CheckCircle className="h-6 w-6" />}
        color="green"
      />
      
      <StatCard
        title={t('dashboard.offlineNodes')}
        value={stats.offline}
        icon={<XCircle className="h-6 w-6" />}
        color="red"
      />
      
      <StatCard
        title={t('dashboard.routers')}
        value={stats.byRole.ROUTER || 0}
        icon={<Router className="h-6 w-6" />}
        color="purple"
      />
    </div>
  );
};

const StatCard = ({ title, value, icon, color }) => (
  <div className={cn(
    "p-4 rounded-lg border",
    `border-${color}-200 bg-${color}-50`
  )}>
    <div className="flex items-center justify-between">
      <div>
        <p className="text-sm text-gray-600">{title}</p>
        <p className={cn("text-2xl font-bold", `text-${color}-600`)}>
          {value}
        </p>
      </div>
      <div className={cn("text-", `${color}-500`)}>
        {icon}
      </div>
    </div>
  </div>
);
```

### 7.5 Implementing Real-Time Features

**Example**: Live telemetry dashboard with charts.

```typescript
// 1. Telemetry data management
const useTelemetryData = (nodeNum: number) => {
  const [telemetryHistory, setTelemetryHistory] = useState<TelemetryData[]>([]);
  const { connection } = useDevice();
  
  useEffect(() => {
    if (!connection) return;
    
    const unsubscribe = connection.events.onTelemetryPacket.subscribe((packet) => {
      if (packet.from === nodeNum) {
        setTelemetryHistory(prev => [
          ...prev.slice(-100), // Keep last 100 readings
          {
            timestamp: packet.rxTime,
            ...packet.data,
          }
        ]);
      }
    });
    
    return unsubscribe;
  }, [connection, nodeNum]);
  
  return telemetryHistory;
};

// 2. Real-time chart component
const TelemetryChart = ({ nodeNum }: { nodeNum: number }) => {
  const telemetryData = useTelemetryData(nodeNum);
  const chartRef = useRef<HTMLCanvasElement>(null);
  
  useEffect(() => {
    if (!chartRef.current || !telemetryData.length) return;
    
    // Simple canvas-based chart
    const ctx = chartRef.current.getContext('2d');
    const width = chartRef.current.width;
    const height = chartRef.current.height;
    
    // Clear canvas
    ctx.clearRect(0, 0, width, height);
    
    // Draw battery voltage over time
    const voltageData = telemetryData.map(d => d.voltage || 0);
    const maxVoltage = Math.max(...voltageData);
    const minVoltage = Math.min(...voltageData);
    
    ctx.strokeStyle = '#3b82f6';
    ctx.lineWidth = 2;
    ctx.beginPath();
    
    voltageData.forEach((voltage, index) => {
      const x = (index / (voltageData.length - 1)) * width;
      const y = height - ((voltage - minVoltage) / (maxVoltage - minVoltage)) * height;
      
      if (index === 0) {
        ctx.moveTo(x, y);
      } else {
        ctx.lineTo(x, y);
      }
    });
    
    ctx.stroke();
  }, [telemetryData]);
  
  return (
    <div className="p-4 border rounded-lg">
      <h3 className="text-lg font-semibold mb-2">Battery Voltage</h3>
      <canvas ref={chartRef} width={400} height={200} />
      <p className="text-sm text-gray-600 mt-2">
        Latest: {telemetryData[telemetryData.length - 1]?.voltage?.toFixed(2)}V
      </p>
    </div>
  );
};
```

### 7.6 Extending the Map Interface

**Example**: Adding custom waypoint management with enhanced features.

```typescript
// 1. Enhanced waypoint store
interface WaypointState {
  waypoints: Map<number, Waypoint>;
  selectedWaypoint: number | null;
  editingWaypoint: number | null;
  
  addWaypoint: (waypoint: Waypoint) => void;
  updateWaypoint: (id: number, updates: Partial<Waypoint>) => void;
  deleteWaypoint: (id: number) => void;
  setSelectedWaypoint: (id: number | null) => void;
}

// 2. Custom waypoint component
const CustomWaypointMarker = ({ waypoint, onEdit, onDelete }) => {
  const [showDetails, setShowDetails] = useState(false);
  
  return (
    <Marker
      longitude={waypoint.longitude}
      latitude={waypoint.latitude}
      onClick={() => setShowDetails(true)}
    >
      <div className="relative">
        <MapPin className="h-6 w-6 text-red-500" />
        
        {showDetails && (
          <div className="absolute bottom-full left-1/2 transform -translate-x-1/2 mb-2 bg-white p-3 rounded-lg shadow-lg border min-w-48">
            <h4 className="font-semibold">{waypoint.name}</h4>
            <p className="text-sm text-gray-600">{waypoint.description}</p>
            <div className="flex space-x-2 mt-2">
              <button 
                onClick={() => onEdit(waypoint)}
                className="text-blue-600 text-sm"
              >
                Edit
              </button>
              <button 
                onClick={() => onDelete(waypoint.id)}
                className="text-red-600 text-sm"
              >
                Delete
              </button>
            </div>
          </div>
        )}
      </div>
    </Marker>
  );
};

// 3. Waypoint management integration
const EnhancedMapPage = () => {
  const { waypoints, addWaypoint, updateWaypoint, deleteWaypoint } = useWaypointStore();
  const { connection } = useDevice();
  
  const handleMapClick = useCallback((event) => {
    const { lngLat } = event;
    
    // Create new waypoint
    const newWaypoint = {
      id: Date.now(),
      name: `Waypoint ${waypoints.size + 1}`,
      description: '',
      latitude: lngLat.lat,
      longitude: lngLat.lng,
      icon: 1, // Default icon
    };
    
    addWaypoint(newWaypoint);
    
    // Send to mesh network
    connection?.sendWaypoint(newWaypoint);
  }, [waypoints.size, addWaypoint, connection]);
  
  return (
    <Map onMapClick={handleMapClick}>
      {Array.from(waypoints.values()).map(waypoint => (
        <CustomWaypointMarker
          key={waypoint.id}
          waypoint={waypoint}
          onEdit={(wp) => setEditingWaypoint(wp.id)}
          onDelete={deleteWaypoint}
        />
      ))}
    </Map>
  );
};
```

### 7.7 Best Practices for Extension

#### 1. Maintain Compatibility
```typescript
// ✅ Good: Extend existing interfaces
interface ExtendedMessage extends Message {
  customData?: CustomData;
}

// ✅ Good: Use composition over modification
const EnhancedMessageItem = ({ message, ...props }) => {
  if (message.customData) {
    return <CustomMessageRenderer message={message} {...props} />;
  }
  return <MessageItem message={message} {...props} />;
};

// ❌ Avoid: Modifying core interfaces directly
```

#### 2. Follow Event Patterns
```typescript
// ✅ Good: Subscribe to existing events
useEffect(() => {
  const unsubscribe = connection.events.onMessagePacket.subscribe(handleCustomMessage);
  return unsubscribe;
}, [connection]);

// ✅ Good: Emit custom events when needed
const customEventEmitter = new SimpleEventDispatcher<CustomEventData>();

// ❌ Avoid: Bypassing the event system
```

#### 3. Maintain Type Safety
```typescript
// ✅ Good: Extend types properly
type ExtendedDeviceStatus = DeviceStatusEnum | 'CUSTOM_STATUS';

interface ExtendedDevice extends Device {
  customStatus?: ExtendedDeviceStatus;
}

// ❌ Avoid: Using any or loosening types
```

#### 4. Performance Considerations
```typescript
// ✅ Good: Optimize rendering
const ExpensiveComponent = memo(({ data }) => {
  const processedData = useMemo(() => 
    expensiveProcessing(data), [data]
  );
  
  return <div>{processedData}</div>;
});

// ✅ Good: Debounce expensive operations
const useDebounced = (value: string, delay: number) => {
  const [debouncedValue, setDebouncedValue] = useState(value);
  
  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  
  return debouncedValue;
};
```

### 7.8 Testing Custom Features

**Testing Strategy**: Comprehensive testing for custom functionality.

```typescript
// 1. Component testing
import { render, screen, fireEvent } from '@testing-library/react';
import { AlertPopup } from './AlertPopup';

describe('AlertPopup', () => {
  it('displays alert message and auto-closes', async () => {
    const onClose = jest.fn();
    const alert = {
      title: 'Test Alert',
      message: 'Test message',
      type: 'emergency'
    };
    
    render(<AlertPopup alert={alert} onClose={onClose} />);
    
    expect(screen.getByText('Test Alert')).toBeInTheDocument();
    expect(screen.getByText('Test message')).toBeInTheDocument();
    
    // Test auto-close after 5 seconds
    await waitFor(() => expect(onClose).toHaveBeenCalled(), { timeout: 5100 });
  });
});

// 2. Store testing
import { renderHook, act } from '@testing-library/react';
import { useAlertStore } from './alertStore';

describe('AlertStore', () => {
  it('adds and removes alerts correctly', () => {
    const { result } = renderHook(() => useAlertStore());
    
    act(() => {
      result.current.addAlert({
        title: 'Test',
        message: 'Test message',
        type: 'info'
      });
    });
    
    expect(result.current.alerts).toHaveLength(1);
    expect(result.current.alerts[0].title).toBe('Test');
    
    act(() => {
      result.current.removeAlert(result.current.alerts[0].id);
    });
    
    expect(result.current.alerts).toHaveLength(0);
  });
});
```

### 7.9 Debugging and Development Tools

#### Development Setup
```typescript
// 1. Enable React DevTools
const App = () => {
  return (
    <>
      <YourApp />
      {process.env.NODE_ENV === 'development' && (
        <TanStackRouterDevtools position="bottom-right" />
      )}
    </>
  );
};

// 2. Debug store state
const DebugPanel = () => {
  const appState = useAppStore();
  const deviceState = useDevice();
  const messageState = useMessageStore();
  
  if (process.env.NODE_ENV !== 'development') return null;
  
  return (
    <div className="fixed bottom-4 left-4 bg-black text-white p-4 rounded max-w-md">
      <h3>Debug Info</h3>
      <pre className="text-xs overflow-auto max-h-40">
        {JSON.stringify({
          selectedDevice: appState.selectedDevice,
          deviceStatus: deviceState.status,
          messageCount: messageState.messages.broadcast.size,
        }, null, 2)}
      </pre>
    </div>
  );
};

// 3. Custom logging
const useDebugLog = (componentName: string) => {
  return useCallback((message: string, data?: any) => {
    if (process.env.NODE_ENV === 'development') {
      console.log(`[${componentName}] ${message}`, data);
    }
  }, [componentName]);
};
```

This comprehensive guide provides the foundation for understanding, recreating, and extending the Meshtastic web frontend. The modular architecture, modern technology stack, and well-defined patterns make it an excellent foundation for mesh networking applications.

For practical implementation, start with the basic component structure, implement state management with Zustand, add device communication through the transport layer, and gradually extend functionality while maintaining compatibility with the existing infrastructure.