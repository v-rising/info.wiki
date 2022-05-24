Type: ProjectM.UI.DangerTextParentSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.DangerTextParentSystem/<>c__DisplayClass3_0
		ProjectM.UI.DangerTextParentSystem/<>c__DisplayClass3_1
		ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.UI.DangerTextParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2

	Field: _DangerTextParent
		Type: ProjectM.UI.DangerTextParent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_24
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x014200C0
		Ram Offset 0x181420cc0
		Virtual Method Slot: 6

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01420010
		Ram Offset 0x181420c10
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x014201C0
		Ram Offset 0x181420dc0
		Virtual Method Slot: 13

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01420A00
		Ram Offset 0x181421600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localUser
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
		File Offset 0x0141FBC0
		Ram Offset 0x1814207c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01420B20
		Ram Offset 0x181421720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01420C80
		Ram Offset 0x181421880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01420EC0
		Ram Offset 0x181421ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 