Type: ProjectM.StressTestClientManager:
	Base Class: 
		System.Object

	Interfaces:

	Field: _StressTestClients
		Type: System.Collections.Generic.List`1<ProjectM.StressTestClient>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _IsPaused
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _UseThreading
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: _Stop
		Type: System.Boolean
		Offset in Defining Type: 0x1A
		Has Default: False

	Field: _Thread
		Type: System.Threading.Thread
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ThreadSleepDurationMs
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_ClientCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02C167D0
		Ram Offset 0x182c179d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C16670
		Ram Offset 0x182c17870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: useThreading
			Type: System.Boolean
			Default Value: True
	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.StressTestClient
		File Offset 0x02C15AE0
		Ram Offset 0x182c16ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: clientConnectData
			Type: Stunlock.Network.ClientConnectData
			Default Value: 
		Parameter 2:
			Name: characterName
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: move
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: attack
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: respawn
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: createThreaded
			Type: System.Boolean
			Default Value: 
	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C15E40
		Ram Offset 0x182c17040
		Virtual Method Slot: 65535

	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C15C70
		Ram Offset 0x182c16e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stressTestClient
			Type: ProjectM.StressTestClient
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C16660
		Ram Offset 0x182c17860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeNow
			Type: System.Single
			Default Value: 
	Method: UpdateInternal:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C16590
		Ram Offset 0x182c17790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeNow
			Type: System.Single
			Default Value: 
	Method: ThreadUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C16410
		Ram Offset 0x182c17610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C16050
		Ram Offset 0x182c17250
		Virtual Method Slot: 65535

	Method: SpreadInWorld:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C16170
		Ram Offset 0x182c17370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainChunks
			Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk>
			Default Value: 
	Method: AdminAuth:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C158A0
		Ram Offset 0x182c16aa0
		Virtual Method Slot: 65535

	Method: SendChatEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C15F30
		Ram Offset 0x182c17130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: msg
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: msgType
			Type: ProjectM.Network.ChatMessageType
			Default Value: 
	Method: ConfigSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C159A0
		Ram Offset 0x182c16ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: move
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: attack
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: respawn
			Type: System.Boolean
			Default Value: 
	Method: TestIncorrectReconnect:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C16290
		Ram Offset 0x182c17490
		Virtual Method Slot: 65535
