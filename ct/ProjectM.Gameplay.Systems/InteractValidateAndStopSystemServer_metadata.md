Type: ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/<>c__DisplayClass11_0
		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/<>c__DisplayClass12_0
		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/<>c__DisplayClass13_0
		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ClearInteractedUpon
		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_SetInteractedUpon
		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopInteractJob
		ProjectM.Gameplay.Systems.InteractValidateAndStopSystemServer/ProjectM.Gameplay.Systems.<>c__DisplayClass_ValidateInteractorsJob

	Field: _StopInteractQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _DayNightCycle
		Type: SingletonAccessor`1<ProjectM.DayNightCycle>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>ClearInteractedUpon_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>ClearInteractedUpon_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>SetInteractedUpon_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>SetInteractedUpon_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>StopInteractJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>StopInteractJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <>ValidateInteractorsJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>ValidateInteractorsJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028DCF90
		Ram Offset 0x1828de190
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028DD240
		Ram Offset 0x1828de440
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028DD2A0
		Ram Offset 0x1828de4a0
		Virtual Method Slot: 13

	Method: StopInteractJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028DD970
		Ram Offset 0x1828deb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: buffer
			Type: EntityCommandBufferSafe
			Default Value: 
	Method: ValidateInteractorsJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028DE0F0
		Ram Offset 0x1828df2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: interactValidator
			Type: ProjectM.InteractValidator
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
		File Offset 0x028DC790
		Ram Offset 0x1828dd990
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForClearInteractedUpon_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028DDAE0
		Ram Offset 0x1828dece0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetInteractedUpon_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028DDC40
		Ram Offset 0x1828dee40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForStopInteractJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028DDDD0
		Ram Offset 0x1828defd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForValidateInteractorsJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028DDF60
		Ram Offset 0x1828df160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_ClearInteractedUpon_RunWithoutJobSystem_000014F4$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028DC6F0
		Ram Offset 0x1828dd8f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ValidateInteractorsJob_RunWithoutJobSystem_0000150F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028DC740
		Ram Offset 0x1828dd940
		Virtual Method Slot: 65535
