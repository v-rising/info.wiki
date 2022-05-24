Type: Stunlock.Network.Steam.Wrapper.SteamNetConnections:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		Stunlock.Network.Steam.Wrapper.SteamNetConnections/BufferConfig
		Stunlock.Network.Steam.Wrapper.SteamNetConnections/SocketStatus
		Stunlock.Network.Steam.Wrapper.SteamNetConnections/ClientStatus
		Stunlock.Network.Steam.Wrapper.SteamNetConnections/<>c

	Static Field: _ClientConnectionUpdates
		Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _SocketConnectionUpdates
		Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamListenSocket,Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>>
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _MostRecentUpdates
		Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<Steamworks.HSteamNetConnection,Steamworks.SteamNetConnectionStatusChangedCallback_t>
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: _NewUpdates
		Type: System.Collections.Generic.Queue`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: _CachedQueues
		Type: System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>>
		Offset in Defining Type: 0x20
		Has Default: False

	Static Field: _SocketStatuses
		Type: System.Collections.Generic.Dictionary`2<Steamworks.HSteamListenSocket,Stunlock.Network.Steam.Wrapper.SteamNetConnections/SocketStatus>
		Offset in Defining Type: 0x28
		Has Default: False

	Static Field: _ClientStatuses
		Type: System.Collections.Generic.Dictionary`2<Steamworks.HSteamNetConnection,Stunlock.Network.Steam.Wrapper.SteamNetConnections/ClientStatus>
		Offset in Defining Type: 0x30
		Has Default: False

	Static Field: _TempSocketsToRemoveList
		Type: System.Collections.Generic.List`1<Steamworks.HSteamListenSocket>
		Offset in Defining Type: 0x38
		Has Default: False

	Static Field: _TempConnectionsToRemoveList
		Type: System.Collections.Generic.List`1<Steamworks.HSteamNetConnection>
		Offset in Defining Type: 0x40
		Has Default: False

	Static Field: _Initialized
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Static Field: _ManualUpdating
		Type: System.Boolean
		Offset in Defining Type: 0x49
		Has Default: False

	Static Field: _PollingThread
		Type: System.Threading.Thread
		Offset in Defining Type: 0x50
		Has Default: False

	Static Field: _ShuttingDown
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Static Field: _PollClientUpdates
		Type: System.Boolean
		Offset in Defining Type: 0x59
		Has Default: False

	Static Field: _PollServerUpdates
		Type: System.Boolean
		Offset in Defining Type: 0x5A
		Has Default: False

	Static Field: _ServerConnectionStatusChangedCallback
		Type: Steamworks.Callback`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>
		Offset in Defining Type: 0x60
		Has Default: False

	Static Field: _ClientConnectionStatusChangedCallback
		Type: Steamworks.Callback`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>
		Offset in Defining Type: 0x68
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D7AB70
		Ram Offset 0x185d7bd70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bufferConfig
			Type: Stunlock.Network.Steam.Wrapper.SteamNetConnections/BufferConfig
			Default Value: 
		Parameter 1:
			Name: manualUpdating
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: pollClientUpdates
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: pollServerUpdates
			Type: System.Boolean
			Default Value: 
	Method: PollingThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D7B340
		Ram Offset 0x185d7c540
		Virtual Method Slot: 65535

	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D7B3E0
		Ram Offset 0x185d7c5e0
		Virtual Method Slot: 65535

	Method: NewNetworkConnectionCallback:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D7B1F0
		Ram Offset 0x185d7c3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionUpdate
			Type: Steamworks.SteamNetConnectionStatusChangedCallback_t
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D7B660
		Ram Offset 0x185d7c860
		Virtual Method Slot: 65535

	Method: DoUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D79EB0
		Ram Offset 0x185d7b0b0
		Virtual Method Slot: 65535

	Method: HandleNewUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D7A070
		Ram Offset 0x185d7b270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionUpdate
			Type: Steamworks.SteamNetConnectionStatusChangedCallback_t
			Default Value: 
	Method: CleanUpInactiveSockets:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D79A70
		Ram Offset 0x185d7ac70
		Virtual Method Slot: 65535

	Method: CleanupInactiveClients:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D79C90
		Ram Offset 0x185d7ae90
		Virtual Method Slot: 65535

	Method: CleanupInactiveData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04C412F0
		Ram Offset 0x184c424f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: isActive
			Type: System.Func`2<TValue, System.Boolean>
			Default Value: 
		Parameter 1:
			Name: lastUpdated
			Type: System.Func`2<TValue, System.DateTime>
			Default Value: 
		Parameter 2:
			Name: statuses
			Type: System.Collections.Generic.Dictionary`2<TKey, TValue>
			Default Value: 
		Parameter 3:
			Name: tempRemoveList
			Type: System.Collections.Generic.List`1<TKey>
			Default Value: 
		Parameter 4:
			Name: connectionUpdateDictionary
			Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<TKey, Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>>
			Default Value: 
	Method: TryGetClientConnectionUpdate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05D7B4F0
		Ram Offset 0x185d7c6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionId
			Type: Steamworks.HSteamNetConnection
			Default Value: 
		Parameter 1:
			Name: clientConnectionUpdate
			Type: Steamworks.SteamNetConnectionStatusChangedCallback_t
			Default Value: 
	Method: TryGetSocketConnectionUpdate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05D7B5F0
		Ram Offset 0x185d7c7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socketId
			Type: Steamworks.HSteamListenSocket
			Default Value: 
		Parameter 1:
			Name: socketConnectionUpdate
			Type: Steamworks.SteamNetConnectionStatusChangedCallback_t
			Default Value: 
	Method: TryGetConnectionUpdate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04C423A0
		Ram Offset 0x184c435a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: targetDictionary
			Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentDictionary`2<TKey, Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<Steamworks.SteamNetConnectionStatusChangedCallback_t>>
			Default Value: 
		Parameter 2:
			Name: connectionStateUpdate
			Type: Steamworks.SteamNetConnectionStatusChangedCallback_t
			Default Value: 
	Method: TryGetCurrentConnectionState:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05D7B560
		Ram Offset 0x185d7c760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionId
			Type: Steamworks.HSteamNetConnection
			Default Value: 
		Parameter 1:
			Name: connectionState
			Type: Steamworks.SteamNetConnectionStatusChangedCallback_t
			Default Value: 