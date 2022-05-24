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
		File Offset 0x011FED90
		Ram Offset 0x1811ff990
		Virtual Method Slot: 65535

	Method: get_SpawnablePrefabNameLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Collections.FixedString128>
		File Offset 0x00FDE970
		Ram Offset 0x180fdf570
		Virtual Method Slot: 65535

	Method: get_PrefabNameToPrefabGuidLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<Unity.Collections.FixedString128, ProjectM.PrefabGUID>
		File Offset 0x011FECC0
		Ram Offset 0x1811ff8c0
		Virtual Method Slot: 65535

	Method: get_PrefabNameLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Collections.FixedString128>
		File Offset 0x011FECB0
		Ram Offset 0x1811ff8b0
		Virtual Method Slot: 65535

	Method: get_PrefabGuidLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.AssetGuid>
		File Offset 0x011FEC80
		Ram Offset 0x1811ff880
		Virtual Method Slot: 65535

	Method: get_PrefabLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
		File Offset 0x011FECA0
		Ram Offset 0x1811ff8a0
		Virtual Method Slot: 65535

	Method: get_PrefabInheritanceBaseToVariantsLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID, ProjectM.PrefabGUID>
		File Offset 0x011FEC90
		Ram Offset 0x1811ff890
		Virtual Method Slot: 65535

	Method: get_ScrollingCombatTextEventPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FED30
		Ram Offset 0x1811ff930
		Virtual Method Slot: 65535

	Method: get_DropItemPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FE860
		Ram Offset 0x1811ff460
		Virtual Method Slot: 65535

	Method: get_NetworkedSequencePrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FE9E0
		Ram Offset 0x1811ff5e0
		Virtual Method Slot: 65535

	Method: get_DeathContainerPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FE800
		Ram Offset 0x1811ff400
		Virtual Method Slot: 65535

	Method: get_PlayerDeathContainerAnyonePrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FEB00
		Ram Offset 0x1811ff700
		Virtual Method Slot: 65535

	Method: get_PlayerDeathContainerClanMembersPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FEB60
		Ram Offset 0x1811ff760
		Virtual Method Slot: 65535

	Method: get_PlayerDeathContainerOnlySelfPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FEBC0
		Ram Offset 0x1811ff7c0
		Virtual Method Slot: 65535

	Method: get_UserMapZoneDataPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FEEC0
		Ram Offset 0x1811ffac0
		Virtual Method Slot: 65535

	Method: get_TeleportBuffPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FEDA0
		Ram Offset 0x1811ff9a0
		Virtual Method Slot: 65535

	Method: get_BossWoundedBuffPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FE500
		Ram Offset 0x1811ff100
		Virtual Method Slot: 65535

	Method: get_PlayerCombatBuffPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FEAA0
		Ram Offset 0x1811ff6a0
		Virtual Method Slot: 65535

	Method: get_ClanTeamPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FE7A0
		Ram Offset 0x1811ff3a0
		Virtual Method Slot: 65535

	Method: get_ClanInvitePrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FE6E0
		Ram Offset 0x1811ff2e0
		Virtual Method Slot: 65535

	Method: get_PlayerTeamPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FEC20
		Ram Offset 0x1811ff820
		Virtual Method Slot: 65535

	Method: get_CastleTeamPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FE5C0
		Ram Offset 0x1811ff1c0
		Virtual Method Slot: 65535

	Method: get_AbilityGroupSlotPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FE440
		Ram Offset 0x1811ff040
		Virtual Method Slot: 65535

	Method: get_HideCharacterBuff:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FE980
		Ram Offset 0x1811ff580
		Virtual Method Slot: 65535

	Method: get_CastleRoomPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FE560
		Ram Offset 0x1811ff160
		Virtual Method Slot: 65535

	Method: get_BloodFountainPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FE4A0
		Ram Offset 0x1811ff0a0
		Virtual Method Slot: 65535

	Method: get_TerritoryTesterPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FEE00
		Ram Offset 0x1811ffa00
		Virtual Method Slot: 65535

	Method: get_TopDownCameraPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FEE60
		Ram Offset 0x1811ffa60
		Virtual Method Slot: 65535

	Method: get_OrbitCameraPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FEA40
		Ram Offset 0x1811ff640
		Virtual Method Slot: 65535

	Method: get_FreeCameraPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FE8C0
		Ram Offset 0x1811ff4c0
		Virtual Method Slot: 65535

	Method: get_SCTCollection:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FECD0
		Ram Offset 0x1811ff8d0
		Virtual Method Slot: 65535

	Method: get_GeneralGameplayCollection:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FE920
		Ram Offset 0x1811ff520
		Virtual Method Slot: 65535

	Method: get_CharacterHUDEntryCollectionPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FE680
		Ram Offset 0x1811ff280
		Virtual Method Slot: 65535

	Method: get_ClanSystemSettings:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FE740
		Ram Offset 0x1811ff340
		Virtual Method Slot: 65535

	Method: get_CharacterCustomizationSettings:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FE620
		Ram Offset 0x1811ff220
		Virtual Method Slot: 65535

	Method: get_VampirePvPRespawnBuff:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x011FEF20
		Ram Offset 0x1811ffb20
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x011FCCA0
		Ram Offset 0x1811fd8a0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x011FD130
		Ram Offset 0x1811fdd30
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x011FD210
		Ram Offset 0x1811fde10
		Virtual Method Slot: 13

	Method: RegisterGameData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011FD3F0
		Ram Offset 0x1811fdff0
		Virtual Method Slot: 65535

	Method: CleanUpDestroyedPrefabs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011FBCB0
		Ram Offset 0x1811fc8b0
		Virtual Method Slot: 65535

	Method: RegisterPrefabs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011FDBD0
		Ram Offset 0x1811fe7d0
		Virtual Method Slot: 65535

	Method: RegisterPrefabInheritances:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011FDA60
		Ram Offset 0x1811fe660
		Virtual Method Slot: 65535

	Method: IsInitialized:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x011FBFF0
		Ram Offset 0x1811fcbf0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x011FC2F0
		Ram Offset 0x1811fcef0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForAddToLookups_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011FDDA0
		Ram Offset 0x1811fe9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGroupEntityNameCollectionBuffers_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011FDF70
		Ram Offset 0x1811feb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterPrefabs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011FE2A0
		Ram Offset 0x1811feea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterPrefabInheritances_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011FE140
		Ram Offset 0x1811fed40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_AddToLookups_RunWithoutJobSystem_00000BF9$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011FBE60
		Ram Offset 0x1811fca60
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GroupEntityNameCollectionBuffers_RunWithoutJobSystem_00000C02$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011FBF00
		Ram Offset 0x1811fcb00
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CleanUpDestroyedPrefabs_RunWithoutJobSystem_00000C0A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011FBEB0
		Ram Offset 0x1811fcab0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterPrefabs_RunWithoutJobSystem_00000C11$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011FBFA0
		Ram Offset 0x1811fcba0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterPrefabInheritances_RunWithoutJobSystem_00000C1A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011FBF50
		Ram Offset 0x1811fcb50
		Virtual Method Slot: 65535
