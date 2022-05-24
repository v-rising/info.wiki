Type: ProjectM.Terrain.SetupChunkArraysSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _SingletonEntityQuery_ProcessChunkTask_2
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A20480
		Ram Offset 0x182a21680
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A204C0
		Ram Offset 0x182a216c0
		Virtual Method Slot: 13

	Method: AttachTileArrays:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A201D0
		Ram Offset 0x182a213d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: terrainEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: chunkSceneId
			Type: ProjectM.Terrain.ChunkSceneId
			Default Value: 
		Parameter 3:
			Name: targetsServer
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: targetsClient
			Type: System.Boolean
			Default Value: 
	Method: AddTileSizedBuffer:
		Accessibility: Private
		Return Type: Unity.Entities.DynamicBuffer`1<T>
		File Offset 0x0194F640
		Ram Offset 0x181950840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: chunkEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02A203D0
		Ram Offset 0x182a215d0
		Virtual Method Slot: 4
