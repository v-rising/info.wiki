Type: ProjectM.DeleteMapMarkerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.DeleteMapMarkerSystem/<>c__DisplayClass3_0
		ProjectM.DeleteMapMarkerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.DeleteMapMarkerSystem/ProjectM.<>c__DisplayClass_TryFindUserCustomMapIcon_LambdaJob0

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>TryFindUserCustomMapIcon_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>TryFindUserCustomMapIcon_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02E518D0
		Ram Offset 0x182e52ad0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02E519F0
		Ram Offset 0x182e52bf0
		Virtual Method Slot: 13

	Method: TryFindUserCustomMapIcon:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02E51B10
		Ram Offset 0x182e52d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: iconEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__2_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E51CC0
		Ram Offset 0x182e52ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: setMapMarkerEvent
			Type: ProjectM.Network.DeleteMapMarkerEvent
			Default Value: 
		Parameter 1:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02E514F0
		Ram Offset 0x182e526f0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E51D10
		Ram Offset 0x182e52f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTryFindUserCustomMapIcon_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02E51EA0
		Ram Offset 0x182e530a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_TryFindUserCustomMapIcon_LambdaJob0_RunWithoutJobSystem_00000609$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E514A0
		Ram Offset 0x182e526a0
		Virtual Method Slot: 65535
