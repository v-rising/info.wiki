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
		File Offset 0x0110EFE0
		Ram Offset 0x18110fbe0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0110F020
		Ram Offset 0x18110fc20
		Virtual Method Slot: 13

	Method: AttachTileArrays:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0110ED30
		Ram Offset 0x18110f930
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
		File Offset 0x0200A2D0
		Ram Offset 0x18200aed0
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0110EF30
		Ram Offset 0x18110fb30
		Virtual Method Slot: 4
