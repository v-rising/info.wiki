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
		File Offset 0x0285CFC0
		Ram Offset 0x18285e1c0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0285D0E0
		Ram Offset 0x18285e2e0
		Virtual Method Slot: 13

	Method: CreateAnnouncement:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0285C280
		Ram Offset 0x18285d480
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
		File Offset 0x0285D2F0
		Ram Offset 0x18285e4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapZoneData
			Type: ProjectM.Terrain.MapZoneData
			Default Value: 
	Method: UpdateState:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0285DB00
		Ram Offset 0x18285ed00
		Virtual Method Slot: 65535

	Method: GetElement:
		Accessibility: Private
		Return Type: ProjectM.UI.MapZoneInfoElement
		File Offset 0x0285C390
		Ram Offset 0x18285d590
		Virtual Method Slot: 65535

	Method: GetMapZoneHelperData:
		Accessibility: Private
		Return Type: ProjectM.UI.MapZoneHelperData
		File Offset 0x0285C690
		Ram Offset 0x18285d890
		Virtual Method Slot: 65535

	Method: TryGetMapZoneDataForWorldPos:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0285D350
		Ram Offset 0x18285e550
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0285C860
		Ram Offset 0x18285da60
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForGetElement_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0285D550
		Ram Offset 0x18285e750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetElement_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0285D6B0
		Ram Offset 0x18285e8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetMapZoneHelperData_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0285D810
		Ram Offset 0x18285ea10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTryGetMapZoneDataForWorldPos_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0285D970
		Ram Offset 0x18285eb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0_RunWithoutJobSystem_00000ED5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0285C810
		Ram Offset 0x18285da10
		Virtual Method Slot: 65535
