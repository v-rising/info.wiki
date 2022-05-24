Type: ProjectM.Pathfinding.PathfindingSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Pathfinding.PathfindingSystem/PathfindingJob

	Static Field: SMOOTHING_PASSES
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Field: _PathfindingQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _SingletonEntityQuery_ShowAi_0
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x052CDBA0
		Ram Offset 0x1852ceda0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x052CDD20
		Ram Offset 0x1852cef20
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x052CDD60
		Ram Offset 0x1852cef60
		Virtual Method Slot: 13

	Method: ExecutePathRequestSynchronously:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x052CD4D0
		Ram Offset 0x1852ce6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystemBase
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
		Parameter 1:
			Name: pathfindingEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: request
			Type: ProjectM.Pathfinding.PathRequest
			Default Value: 
		Parameter 3:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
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
		File Offset 0x052CDAF0
		Ram Offset 0x1852cecf0
		Virtual Method Slot: 4
