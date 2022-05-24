Type: ProjectM.UI.BuildMenuWallpaperOperationSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.BuildMenuWallpaperOperationSystem/<>c__DisplayClass12_0
		ProjectM.UI.BuildMenuWallpaperOperationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _TileModelSpatialLookupMap
		Type: ProjectM.Tiles.TileModelSpatialLookupMap
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _OperationQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _InputState
		Type: ProjectM.InputState
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _SingletonEntityQuery_HybridCameraData_13
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_14
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x118
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00ED3DB0
		Ram Offset 0x180ed49b0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00ED3F70
		Ram Offset 0x180ed4b70
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00ED3FB0
		Ram Offset 0x180ed4bb0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x008248C0
		Ram Offset 0x1808254c0
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00ED4000
		Ram Offset 0x180ed4c00
		Virtual Method Slot: 13

	Method: ShouldUpdateSequences:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00ED4890
		Ram Offset 0x180ed5490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sequenceData
			Type: ProjectM.UI.BuildMenuWallpaperOperationSequenceData
			Default Value: 
		Parameter 1:
			Name: operation
			Type: ProjectM.UI.BuildMenuWallpaperOperation
			Default Value: 
	Method: CanAfford:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00ED30B0
		Ram Offset 0x180ed3cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: styleBlueprintGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ResetSequences:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED4730
		Ram Offset 0x180ed5330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: operationEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: sequenceData
			Type: ProjectM.UI.BuildMenuWallpaperOperationSequenceData
			Default Value: 
	Method: DestroyActiveSequences:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED3240
		Ram Offset 0x180ed3e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: operationEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ResetOperationPreview:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00ED4550
		Ram Offset 0x180ed5150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: operation
			Type: ProjectM.UI.BuildMenuWallpaperOperation
			Default Value: 
	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00ED4900
		Ram Offset 0x180ed5500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localUser
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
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
		File Offset 0x00ED3A50
		Ram Offset 0x180ed4650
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

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00ED3AB0
		Ram Offset 0x180ed46b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00ED4A40
		Ram Offset 0x180ed5640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 