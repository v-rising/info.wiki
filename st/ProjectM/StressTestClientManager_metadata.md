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
		File Offset 0x04BA9770
		Ram Offset 0x184baa370
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA9610
		Ram Offset 0x184baa210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: useThreading
			Type: System.Boolean
			Default Value: True
	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.StressTestClient
		File Offset 0x04BA8A80
		Ram Offset 0x184ba9680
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
		File Offset 0x04BA8DE0
		Ram Offset 0x184ba99e0
		Virtual Method Slot: 65535

	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA8C10
		Ram Offset 0x184ba9810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stressTestClient
			Type: ProjectM.StressTestClient
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA9600
		Ram Offset 0x184baa200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeNow
			Type: System.Single
			Default Value: 
	Method: UpdateInternal:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BA9530
		Ram Offset 0x184baa130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeNow
			Type: System.Single
			Default Value: 
	Method: ThreadUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BA93B0
		Ram Offset 0x184ba9fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA8FF0
		Ram Offset 0x184ba9bf0
		Virtual Method Slot: 65535

	Method: SpreadInWorld:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA9110
		Ram Offset 0x184ba9d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainChunks
			Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk>
			Default Value: 
	Method: AdminAuth:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA8840
		Ram Offset 0x184ba9440
		Virtual Method Slot: 65535

	Method: SendChatEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BA8ED0
		Ram Offset 0x184ba9ad0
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
		File Offset 0x04BA8940
		Ram Offset 0x184ba9540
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
		File Offset 0x04BA9230
		Ram Offset 0x184ba9e30
		Virtual Method Slot: 65535
