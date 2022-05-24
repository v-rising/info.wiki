Type: ProjectM.UI.AnnouncementHUDSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.AnnouncementHUDSystem/<>c__DisplayClass6_0
		ProjectM.UI.AnnouncementHUDSystem/<>c__DisplayClass6_1
		ProjectM.UI.AnnouncementHUDSystem/<>c__DisplayClass7_0
		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob3
		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob4
		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob5
		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob6
		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0

	Field: _AnnouncementParent
		Type: ProjectM.UI.AnnouncementHUDParent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _DayNumberString
		Type: StunLocalization.LocalizedString
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>OnUpdate_LambdaJob4_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>OnUpdate_LambdaJob4_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>OnUpdate_LambdaJob5_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <>OnUpdate_LambdaJob5_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>OnUpdate_LambdaJob6_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <>OnUpdate_LambdaJob6_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <>TryGetMapZone_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: <>TryGetMapZone_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _SingletonEntityQuery_LocalControlled_3
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x110
		Has Default: False

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CAB140
		Ram Offset 0x181cac340
		Virtual Method Slot: 6

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CAB030
		Ram Offset 0x181cac230
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CAB090
		Ram Offset 0x181cac290
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CAB240
		Ram Offset 0x181cac440
		Virtual Method Slot: 13

	Method: TryGetMapZone:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01CAC450
		Ram Offset 0x181cad650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputZoneId
			Type: ProjectM.Terrain.MapZoneId
			Default Value: 
		Parameter 1:
			Name: mapZoneId
			Type: ProjectM.Terrain.MapZoneData
			Default Value: 
		Parameter 2:
			Name: mapZoneEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetZone:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01CAC660
		Ram Offset 0x181cad860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainManager
			Type: ProjectM.Terrain.TerrainManager
			Default Value: 
		Parameter 1:
			Name: zoneType
			Type: ProjectM.Terrain.WorldZone
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__6_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CAC860
		Ram Offset 0x181cada60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: giveProgression
			Type: ProjectM.Network.UnlockProgressionServerEvent
			Default Value: 
	Method: <OnUpdate>b__6_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CAC8C0
		Ram Offset 0x181cadac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: levelUp
			Type: ProjectM.Network.LevelUpServerEvent
			Default Value: 
	Method: <OnUpdate>b__6_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CAC920
		Ram Offset 0x181cadb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: achievementClaimed
			Type: ProjectM.Network.AchievementClaimedServerEvent
			Default Value: 
	Method: <OnUpdate>b__6_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CAC9B0
		Ram Offset 0x181cadbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: discEvent
			Type: ProjectM.Network.MapZoneDiscoveredEvent
			Default Value: 
	Method: <OnUpdate>b__6_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CACAE0
		Ram Offset 0x181cadce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: announcement
			Type: ProjectM.UI.BasicAnnouncement
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01CAA3F0
		Ram Offset 0x181cab5f0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CACB60
		Ram Offset 0x181cadd60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CACCC0
		Ram Offset 0x181cadec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CACE20
		Ram Offset 0x181cae020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob3_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CACF80
		Ram Offset 0x181cae180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob4_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CAD0E0
		Ram Offset 0x181cae2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob5_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CAD240
		Ram Offset 0x181cae440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob6_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CAD3A0
		Ram Offset 0x181cae5a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTryGetMapZone_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CAD500
		Ram Offset 0x181cae700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000002A9$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CAA350
		Ram Offset 0x181cab550
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_TryGetMapZone_LambdaJob0_RunWithoutJobSystem_000002D5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CAA3A0
		Ram Offset 0x181cab5a0
		Virtual Method Slot: 65535
