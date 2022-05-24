Type: ProjectM.ShowCommandBufferStatsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ShowCommandBufferStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _IsServer
		Type: System.Boolean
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

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047D8F20
		Ram Offset 0x1847d9b20
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047D8F80
		Ram Offset 0x1847d9b80
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__2_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047D90D0
		Ram Offset 0x1847d9cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: inputCommandBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.InputCommandBufferElement>
			Default Value: 
		Parameter 2:
			Name: inputCommandDataProxy
			Type: ProjectM.Network.InputCommandDataProxy
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x047D8CF0
		Ram Offset 0x1847d98f0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x047D9650
		Ram Offset 0x1847da250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 