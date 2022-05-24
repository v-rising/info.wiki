Type: ProjectM.BuildMenuImpairSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.BuildMenuImpairSystem/<>c__DisplayClass0_0
		ProjectM.BuildMenuImpairSystem/ProjectM.<>c__DisplayClass_CloseBuildMenuImpairedSystem

	Field: <>CloseBuildMenuImpairedSystem_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>CloseBuildMenuImpairedSystem_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_2
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CB9600
		Ram Offset 0x181cba800
		Virtual Method Slot: 13

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01CB9840
		Ram Offset 0x181cbaa40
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01CB9380
		Ram Offset 0x181cba580
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCloseBuildMenuImpairedSystem_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CB9960
		Ram Offset 0x181cbab60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 