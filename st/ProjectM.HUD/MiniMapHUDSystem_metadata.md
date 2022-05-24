Type: ProjectM.UI.MiniMapHUDSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.MiniMapHUDSystem/CurrentTextureData
		ProjectM.UI.MiniMapHUDSystem/<>c__DisplayClass21_0
		ProjectM.UI.MiniMapHUDSystem/<>c__DisplayClass21_1
		ProjectM.UI.MiniMapHUDSystem/<>c__DisplayClass27_0
		ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_TileModelSpatialLookupMap
		ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions
		ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_FindPlayerZone

	Field: _MiniMapParent
		Type: ProjectM.UI.MiniMapHUDParent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _MapScale
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _RevealMapPresentationSystem
		Type: ProjectM.UI.RevealMapPresentationSystem
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _WorldZoneCollectionQueries
		Type: ProjectM.WorldZoneCollectionQueries
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _CurrentZoneData
		Type: ProjectM.UI.MiniMapHUDSystem/CurrentTextureData
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _LastMapRotation
		Type: System.Single
		Offset in Defining Type: 0x124
		Has Default: False

	Field: <>TileModelSpatialLookupMap_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x128
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x130
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x140
		Has Default: False

	Field: <>UpdateMapIconPositions_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x148
		Has Default: False

	Field: <>UpdateMapIconPositions_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x158
		Has Default: False

	Field: <>FindPlayerZone_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x160
		Has Default: False

	Field: <>FindPlayerZone_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x170
		Has Default: False

	Method: get_LockRotation:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x008293D0
		Ram Offset 0x180829fd0
		Virtual Method Slot: 65535

	Method: set_LockRotation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00829400
		Ram Offset 0x18082a000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00825960
		Ram Offset 0x180826560
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00825B30
		Ram Offset 0x180826730
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00825B80
		Ram Offset 0x180826780
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00825BF0
		Ram Offset 0x1808267f0
		Virtual Method Slot: 7

	Method: TryInitializeMiniMap:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00828920
		Ram Offset 0x180829520
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00825C20
		Ram Offset 0x180826820
		Virtual Method Slot: 13

	Method: DeleteCustomMapMarker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00824EF0
		Ram Offset 0x180825af0
		Virtual Method Slot: 65535

	Method: GetCameraRotation:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x008250E0
		Ram Offset 0x180825ce0
		Virtual Method Slot: 65535

	Method: SetMapActive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x008284F0
		Ram Offset 0x1808290f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: TryGetZoneMapData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00828690
		Ram Offset 0x180829290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainManager
			Type: ProjectM.Terrain.TerrainManager
			Default Value: 
		Parameter 1:
			Name: currentPlayerChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 2:
			Name: zoneMapTexture
			Type: UnityEngine.Texture2D
			Default Value: 
		Parameter 3:
			Name: projectionMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 4:
			Name: zoneType
			Type: ProjectM.Terrain.WorldZone
			Default Value: 
	Method: TryGetPlayerChunk:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00828530
		Ram Offset 0x180829130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainManager
			Type: ProjectM.Terrain.TerrainManager
			Default Value: 
		Parameter 1:
			Name: terrainChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 2:
			Name: zoneType
			Type: ProjectM.Terrain.WorldZone
			Default Value: 
	Method: FindZoneEntity:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00824F40
		Ram Offset 0x180825b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 1:
			Name: zoneType
			Type: ProjectM.Terrain.WorldZone
			Default Value: 
	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00825220
		Ram Offset 0x180825e20
		Virtual Method Slot: 14

		Parameter 0:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 1:
			Name: keyFlags
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 2:
			Name: analogFlags
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <TryInitializeMiniMap>b__17_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00828D50
		Ram Offset 0x180829950
		Virtual Method Slot: 65535

	Method: <TryInitializeMiniMap>b__17_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00828DB0
		Ram Offset 0x1808299b0
		Virtual Method Slot: 65535

	Method: <TryInitializeMiniMap>b__17_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00828E10
		Ram Offset 0x180829a10
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x008253B0
		Ram Offset 0x180825fb0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00829040
		Ram Offset 0x180829c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateMapIconPositions_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008291D0
		Ram Offset 0x180829dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForFindPlayerZone_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00828EE0
		Ram Offset 0x180829ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_TileModelSpatialLookupMap_RunWithoutJobSystem_00000F1A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00825310
		Ram Offset 0x180825f10
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateMapIconPositions_RunWithoutJobSystem_00000F2A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00825360
		Ram Offset 0x180825f60
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FindPlayerZone_RunWithoutJobSystem_00000F33$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008252C0
		Ram Offset 0x180825ec0
		Virtual Method Slot: 65535
