Type: ProjectM.PrefabCollectionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.PrefabCollectionSystem/Initialized
		ProjectM.PrefabCollectionSystem/<>c__DisplayClass118_0
		ProjectM.PrefabCollectionSystem/<>c__DisplayClass119_0
		ProjectM.PrefabCollectionSystem/<>c__DisplayClass120_0
		ProjectM.PrefabCollectionSystem/<>c__DisplayClass121_0
		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_AddToLookups
		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_GroupEntityNameCollectionBuffers
		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_CleanUpDestroyedPrefabs
		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabs
		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabInheritances

	Field: _RegisterPrefabQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _RegisterPrefabInheritanceQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _GameDataQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _RegisterPrefabWithoutSilentQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _GameDataWithoutSilentQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _SpawnablePrefabNameToGuidMap
		Type: Unity.Collections.NativeHashMap`2<Unity.Collections.FixedString128,ProjectM.PrefabGUID>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _SpawnablePrefabGuidToNameMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Collections.FixedString128>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _PrefabNameToGuidMap
		Type: Unity.Collections.NativeHashMap`2<Unity.Collections.FixedString128,ProjectM.PrefabGUID>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _PrefabGuidToNameMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Collections.FixedString128>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _PrefabGuidToAssetGuidMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.AssetGuid>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _PrefabGuidToEntityMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _PrefabInheritanceBaseToVariantsLookupMap
		Type: Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: ImportedAssetCounter
		Type: System.Int32
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: ScrollingCombatTextEventPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xDC
		Has Default: False

	Field: DropItemPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: NetworkedSequencePrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xE4
		Has Default: False

	Field: DeathContainerPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: PlayerDeathContainerAnyonePrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xEC
		Has Default: False

	Field: PlayerDeathContainerClanMembersPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: PlayerDeathContainerOnlySelfPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xF4
		Has Default: False

	Field: UserMapZoneDataPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: TeleportBuffPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xFC
		Has Default: False

	Field: BossWoundedBuffPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x100
		Has Default: False

	Field: PlayerCombatBuffPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x104
		Has Default: False

	Field: ClanTeamPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x108
		Has Default: False

	Field: ClanInvitePrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x10C
		Has Default: False

	Field: PlayerTeamPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x110
		Has Default: False

	Field: CastleTeamPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x114
		Has Default: False

	Field: AbilityGroupSlotPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x118
		Has Default: False

	Field: HideCharacterBuffGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x11C
		Has Default: False

	Field: CastleRoomPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x120
		Has Default: False

	Field: BloodFountainGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x124
		Has Default: False

	Field: TerritoryTesterPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x128
		Has Default: False

	Field: TopDownCameraPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x12C
		Has Default: False

	Field: OrbitCameraPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x130
		Has Default: False

	Field: FreeCameraPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x134
		Has Default: False

	Field: SCTCollectionGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x138
		Has Default: False

	Field: GeneralGameplayCollectionGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x13C
		Has Default: False

	Field: CharacterHUDEntryCollectionGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x140
		Has Default: False

	Field: ClanSystemSettingsGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x144
		Has Default: False

	Field: CharacterCustomizationSettingsGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x148
		Has Default: False

	Field: VampirePvPRespawnBuffPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x14C
		Has Default: False

	Field: <>AddToLookups_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x150
		Has Default: False

	Field: <>AddToLookups_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x160
		Has Default: False

	Field: <>GroupEntityNameCollectionBuffers_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x168
		Has Default: False

	Field: <>GroupEntityNameCollectionBuffers_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x178
		Has Default: False

	Field: <>CleanUpDestroyedPrefabs_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x180
		Has Default: False

	Field: <>RegisterPrefabs_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x188
		Has Default: False

	Field: <>RegisterPrefabs_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x198
		Has Default: False

	Field: <>RegisterPrefabInheritances_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: <>RegisterPrefabInheritances_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1B0
		Has Default: False

	Method: get_SpawnablePrefabNameToPrefabGuidLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<Unity.Collections.FixedString128, ProjectM.PrefabGUID>
		File Offset 0x02BC86E0
		Ram Offset 0x182bc98e0
		Virtual Method Slot: 65535

	Method: get_SpawnablePrefabNameLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Collections.FixedString128>
		File Offset 0x027DB100
		Ram Offset 0x1827dc300
		Virtual Method Slot: 65535

	Method: get_PrefabNameToPrefabGuidLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<Unity.Collections.FixedString128, ProjectM.PrefabGUID>
		File Offset 0x02BC8610
		Ram Offset 0x182bc9810
		Virtual Method Slot: 65535

	Method: get_PrefabNameLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Collections.FixedString128>
		File Offset 0x02BC8600
		Ram Offset 0x182bc9800
		Virtual Method Slot: 65535

	Method: get_PrefabGuidLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.AssetGuid>
		File Offset 0x02BC85D0
		Ram Offset 0x182bc97d0
		Virtual Method Slot: 65535

	Method: get_PrefabLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
		File Offset 0x02BC85F0
		Ram Offset 0x182bc97f0
		Virtual Method Slot: 65535

	Method: get_PrefabInheritanceBaseToVariantsLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID, ProjectM.PrefabGUID>
		File Offset 0x02BC85E0
		Ram Offset 0x182bc97e0
		Virtual Method Slot: 65535

	Method: get_ScrollingCombatTextEventPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC8680
		Ram Offset 0x182bc9880
		Virtual Method Slot: 65535

	Method: get_DropItemPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC81B0
		Ram Offset 0x182bc93b0
		Virtual Method Slot: 65535

	Method: get_NetworkedSequencePrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC8330
		Ram Offset 0x182bc9530
		Virtual Method Slot: 65535

	Method: get_DeathContainerPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC8150
		Ram Offset 0x182bc9350
		Virtual Method Slot: 65535

	Method: get_PlayerDeathContainerAnyonePrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC8450
		Ram Offset 0x182bc9650
		Virtual Method Slot: 65535

	Method: get_PlayerDeathContainerClanMembersPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC84B0
		Ram Offset 0x182bc96b0
		Virtual Method Slot: 65535

	Method: get_PlayerDeathContainerOnlySelfPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC8510
		Ram Offset 0x182bc9710
		Virtual Method Slot: 65535

	Method: get_UserMapZoneDataPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC8810
		Ram Offset 0x182bc9a10
		Virtual Method Slot: 65535

	Method: get_TeleportBuffPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC86F0
		Ram Offset 0x182bc98f0
		Virtual Method Slot: 65535

	Method: get_BossWoundedBuffPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC7E50
		Ram Offset 0x182bc9050
		Virtual Method Slot: 65535

	Method: get_PlayerCombatBuffPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC83F0
		Ram Offset 0x182bc95f0
		Virtual Method Slot: 65535

	Method: get_ClanTeamPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC80F0
		Ram Offset 0x182bc92f0
		Virtual Method Slot: 65535

	Method: get_ClanInvitePrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC8030
		Ram Offset 0x182bc9230
		Virtual Method Slot: 65535

	Method: get_PlayerTeamPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC8570
		Ram Offset 0x182bc9770
		Virtual Method Slot: 65535

	Method: get_CastleTeamPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC7F10
		Ram Offset 0x182bc9110
		Virtual Method Slot: 65535

	Method: get_AbilityGroupSlotPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC7D90
		Ram Offset 0x182bc8f90
		Virtual Method Slot: 65535

	Method: get_HideCharacterBuff:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC82D0
		Ram Offset 0x182bc94d0
		Virtual Method Slot: 65535

	Method: get_CastleRoomPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC7EB0
		Ram Offset 0x182bc90b0
		Virtual Method Slot: 65535

	Method: get_BloodFountainPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC7DF0
		Ram Offset 0x182bc8ff0
		Virtual Method Slot: 65535

	Method: get_TerritoryTesterPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC8750
		Ram Offset 0x182bc9950
		Virtual Method Slot: 65535

	Method: get_TopDownCameraPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC87B0
		Ram Offset 0x182bc99b0
		Virtual Method Slot: 65535

	Method: get_OrbitCameraPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC8390
		Ram Offset 0x182bc9590
		Virtual Method Slot: 65535

	Method: get_FreeCameraPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC8210
		Ram Offset 0x182bc9410
		Virtual Method Slot: 65535

	Method: get_SCTCollection:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC8620
		Ram Offset 0x182bc9820
		Virtual Method Slot: 65535

	Method: get_GeneralGameplayCollection:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC8270
		Ram Offset 0x182bc9470
		Virtual Method Slot: 65535

	Method: get_CharacterHUDEntryCollectionPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC7FD0
		Ram Offset 0x182bc91d0
		Virtual Method Slot: 65535

	Method: get_ClanSystemSettings:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC8090
		Ram Offset 0x182bc9290
		Virtual Method Slot: 65535

	Method: get_CharacterCustomizationSettings:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC7F70
		Ram Offset 0x182bc9170
		Virtual Method Slot: 65535

	Method: get_VampirePvPRespawnBuff:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02BC8870
		Ram Offset 0x182bc9a70
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BC65F0
		Ram Offset 0x182bc77f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BC6A80
		Ram Offset 0x182bc7c80
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BC6B60
		Ram Offset 0x182bc7d60
		Virtual Method Slot: 13

	Method: RegisterGameData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BC6D40
		Ram Offset 0x182bc7f40
		Virtual Method Slot: 65535

	Method: CleanUpDestroyedPrefabs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BC5600
		Ram Offset 0x182bc6800
		Virtual Method Slot: 65535

	Method: RegisterPrefabs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BC7520
		Ram Offset 0x182bc8720
		Virtual Method Slot: 65535

	Method: RegisterPrefabInheritances:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BC73B0
		Ram Offset 0x182bc85b0
		Virtual Method Slot: 65535

	Method: IsInitialized:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02BC5940
		Ram Offset 0x182bc6b40
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02BC5C40
		Ram Offset 0x182bc6e40
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForAddToLookups_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BC76F0
		Ram Offset 0x182bc88f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGroupEntityNameCollectionBuffers_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BC78C0
		Ram Offset 0x182bc8ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterPrefabs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BC7BF0
		Ram Offset 0x182bc8df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterPrefabInheritances_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BC7A90
		Ram Offset 0x182bc8c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_AddToLookups_RunWithoutJobSystem_00000BF9$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BC57B0
		Ram Offset 0x182bc69b0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GroupEntityNameCollectionBuffers_RunWithoutJobSystem_00000C02$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BC5850
		Ram Offset 0x182bc6a50
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CleanUpDestroyedPrefabs_RunWithoutJobSystem_00000C0A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BC5800
		Ram Offset 0x182bc6a00
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterPrefabs_RunWithoutJobSystem_00000C11$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BC58F0
		Ram Offset 0x182bc6af0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterPrefabInheritances_RunWithoutJobSystem_00000C1A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BC58A0
		Ram Offset 0x182bc6aa0
		Virtual Method Slot: 65535
