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
		File Offset 0x00737DF0
		Ram Offset 0x1807389f0
		Virtual Method Slot: 13

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00738030
		Ram Offset 0x180738c30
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
		File Offset 0x00737B70
		Ram Offset 0x180738770
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCloseBuildMenuImpairedSystem_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00738150
		Ram Offset 0x180738d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 