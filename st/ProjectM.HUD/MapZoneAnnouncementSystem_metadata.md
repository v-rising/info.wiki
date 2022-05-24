Type: ProjectM.UI.MapZoneAnnouncementSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.MapZoneAnnouncementSystem/<>c__DisplayClass13_0
		ProjectM.UI.MapZoneAnnouncementSystem/<>c
		ProjectM.UI.MapZoneAnnouncementSystem/<>c__DisplayClass14_0
		ProjectM.UI.MapZoneAnnouncementSystem/<>c__DisplayClass15_0
		ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_GetElement_LambdaJob0
		ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_GetElement_LambdaJob1
		ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_GetMapZoneHelperData_LambdaJob0
		ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _MapZoneHelperData
		Type: ProjectM.UI.MapZoneHelperData
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _Element
		Type: ProjectM.UI.MapZoneInfoElement
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Show
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _StartTime
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: _CurrentZone
		Type: ProjectM.Terrain.MapZoneId
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _CurrentZoneData
		Type: ProjectM.Terrain.MapZoneData
		Offset in Defining Type: 0x54
		Has Default: False

	Field: <>GetElement_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>GetElement_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>GetElement_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>GetElement_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>GetMapZoneHelperData_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>GetMapZoneHelperData_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>TryGetMapZoneDataForWorldPos_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <>TryGetMapZoneDataForWorldPos_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x100
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0107AFC0
		Ram Offset 0x18107bbc0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0107B0E0
		Ram Offset 0x18107bce0
		Virtual Method Slot: 13

	Method: CreateAnnouncement:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0107A280
		Ram Offset 0x18107ae80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: titleKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: StartShowInfo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0107B2F0
		Ram Offset 0x18107bef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapZoneData
			Type: ProjectM.Terrain.MapZoneData
			Default Value: 
	Method: UpdateState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0107BB00
		Ram Offset 0x18107c700
		Virtual Method Slot: 65535

	Method: GetElement:
		Accessibility: Private
		Return Type: ProjectM.UI.MapZoneInfoElement
		File Offset 0x0107A390
		Ram Offset 0x18107af90
		Virtual Method Slot: 65535

	Method: GetMapZoneHelperData:
		Accessibility: Private
		Return Type: ProjectM.UI.MapZoneHelperData
		File Offset 0x0107A690
		Ram Offset 0x18107b290
		Virtual Method Slot: 65535

	Method: TryGetMapZoneDataForWorldPos:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0107B350
		Ram Offset 0x18107bf50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: mapZoneId
			Type: ProjectM.Terrain.MapZoneData
			Default Value: 
		Parameter 2:
			Name: mapZoneEntity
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
		File Offset 0x0107A860
		Ram Offset 0x18107b460
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForGetElement_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0107B550
		Ram Offset 0x18107c150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetElement_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0107B6B0
		Ram Offset 0x18107c2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetMapZoneHelperData_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0107B810
		Ram Offset 0x18107c410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTryGetMapZoneDataForWorldPos_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0107B970
		Ram Offset 0x18107c570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0_RunWithoutJobSystem_00000ED5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0107A810
		Ram Offset 0x18107b410
		Virtual Method Slot: 65535
