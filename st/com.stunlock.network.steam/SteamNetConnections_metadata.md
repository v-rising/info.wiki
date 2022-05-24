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
		File Offset 0x044715C0
		Ram Offset 0x1844721c0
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
		File Offset 0x04471D90
		Ram Offset 0x184472990
		Virtual Method Slot: 65535

	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04471E30
		Ram Offset 0x184472a30
		Virtual Method Slot: 65535

	Method: NewNetworkConnectionCallback:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04471C40
		Ram Offset 0x184472840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionUpdate
			Type: Steamworks.SteamNetConnectionStatusChangedCallback_t
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x044720B0
		Ram Offset 0x184472cb0
		Virtual Method Slot: 65535

	Method: DoUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04470900
		Ram Offset 0x184471500
		Virtual Method Slot: 65535

	Method: HandleNewUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04470AC0
		Ram Offset 0x1844716c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionUpdate
			Type: Steamworks.SteamNetConnectionStatusChangedCallback_t
			Default Value: 
	Method: CleanUpInactiveSockets:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x044704C0
		Ram Offset 0x1844710c0
		Virtual Method Slot: 65535

	Method: CleanupInactiveClients:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x044706E0
		Ram Offset 0x1844712e0
		Virtual Method Slot: 65535

	Method: CleanupInactiveData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03726A70
		Ram Offset 0x183727670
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
		File Offset 0x04471F40
		Ram Offset 0x184472b40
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
		File Offset 0x04472040
		Ram Offset 0x184472c40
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
		File Offset 0x03727B20
		Ram Offset 0x183728720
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
		File Offset 0x04471FB0
		Ram Offset 0x184472bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectionId
			Type: Steamworks.HSteamNetConnection
			Default Value: 
		Parameter 1:
			Name: connectionState
			Type: Steamworks.SteamNetConnectionStatusChangedCallback_t
			Default Value: 