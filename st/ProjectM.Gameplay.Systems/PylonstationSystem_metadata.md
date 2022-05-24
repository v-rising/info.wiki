Type: ProjectM.PylonstationSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.PylonstationSystem/<>c__DisplayClass8_0
		ProjectM.PylonstationSystem/<>c__DisplayClass8_1
		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_ClaimPylonJob
		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpgradePylonJob
		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserBuildingsMap
		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount
		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdatePylons

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ServerBalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _EventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ClaimPylonQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _DestroyPylonQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>ClaimPylonJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>ClaimPylonJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>UpgradePylonJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>UpgradePylonJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>UpdateUserBuildingsMap_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>UpdateUserBuildingsMap_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>UpdateUserHeartCount_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>UpdateUserHeartCount_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <>UpdatePylons_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>UpdatePylons_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_12
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CE45F0
		Ram Offset 0x180ce51f0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CE47E0
		Ram Offset 0x180ce53e0
		Virtual Method Slot: 13

	Method: GetPercentageFromRange:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x00CE39C0
		Ram Offset 0x180ce45c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: penalties
			Type: Unity.Collections.FixedList64`1<ProjectM.CastlePenaltyRange/StructData>
			Default Value: 
		Parameter 1:
			Name: currentAmount
			Type: System.Int32
			Default Value: 
	Method: HandleEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CE3A90
		Ram Offset 0x180ce4690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: upgradeEvent
			Type: ProjectM.Network.UpgradePylonEvent
			Default Value: 
		Parameter 1:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 2:
			Name: networkIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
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
		File Offset 0x00CE3C20
		Ram Offset 0x180ce4820
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForClaimPylonJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CE6AF0
		Ram Offset 0x180ce76f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpgradePylonJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CE7100
		Ram Offset 0x180ce7d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateUserBuildingsMap_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CE6E10
		Ram Offset 0x180ce7a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateUserHeartCount_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CE6FA0
		Ram Offset 0x180ce7ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdatePylons_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CE6C80
		Ram Offset 0x180ce7880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_ClaimPylonJob_RunWithoutJobSystem_00000C5D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CE3B30
		Ram Offset 0x180ce4730
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateUserBuildingsMap_RunWithoutJobSystem_00000C6F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CE3B80
		Ram Offset 0x180ce4780
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateUserHeartCount_RunWithoutJobSystem_00000C78$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CE3BD0
		Ram Offset 0x180ce47d0
		Virtual Method Slot: 65535
