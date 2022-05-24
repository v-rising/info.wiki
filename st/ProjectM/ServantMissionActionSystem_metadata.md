Type: ProjectM.Shared.Systems.ServantMissionActionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Shared.Systems.ServantMissionActionSystem/<>c__DisplayClass14_0
		ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_SendOnMissionJob
		ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_AbortMissionJob

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _StartMissionEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _AbortMissionEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ServantCoffinList
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ServantList
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _AllServantsList
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _ServantMissionSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.ServantMissionSettingsSingleton>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _PostUpdateBarrier
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <>SendOnMissionJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>SendOnMissionJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <>AbortMissionJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>AbortMissionJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xF8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04800DA0
		Ram Offset 0x1848019a0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04800FE0
		Ram Offset 0x184801be0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04801070
		Ram Offset 0x184801c70
		Virtual Method Slot: 13

	Method: TryGetMissionIdForMapZone:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x048019F0
		Ram Offset 0x1848025f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: mapZoneId
			Type: ProjectM.Terrain.MapZoneId
			Default Value: 
		Parameter 2:
			Name: mapZoneDatas
			Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.MapZoneData>
			Default Value: 
		Parameter 3:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: skipProgressionCheck
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: result
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: ValidateThroneAndServants:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04802030
		Ram Offset 0x184802c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: throneEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: fromCharacter
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: teamChecker
			Type: ProjectM.TeamCheckerMain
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
		File Offset 0x04800800
		Ram Offset 0x184801400
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04801D40
		Ram Offset 0x184802940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSendOnMissionJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04801EA0
		Ram Offset 0x184802aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForAbortMissionJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04801BB0
		Ram Offset 0x1848027b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002528$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048007B0
		Ram Offset 0x1848013b0
		Virtual Method Slot: 65535
