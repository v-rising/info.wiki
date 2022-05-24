Type: ProjectM.UI.StartGameLoadMenuViewMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.StartGameLoadMenuViewMapper/<>c
		ProjectM.UI.StartGameLoadMenuViewMapper/<>c__DisplayClass4_0
		ProjectM.UI.StartGameLoadMenuViewMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
		ProjectM.UI.StartGameLoadMenuViewMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SteamPlatformSystem
		Type: ProjectM.Auth.SteamPlatformSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0238DE40
		Ram Offset 0x18238f040
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0238DF80
		Ram Offset 0x18238f180
		Virtual Method Slot: 6

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0238E0C0
		Ram Offset 0x18238f2c0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0238DAB0
		Ram Offset 0x18238ecb0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0238E230
		Ram Offset 0x18238f430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0238E390
		Ram Offset 0x18238f590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 