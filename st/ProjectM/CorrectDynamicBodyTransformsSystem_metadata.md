Type: ProjectM.CorrectDynamicBodyTransformsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.CorrectDynamicBodyTransformsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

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

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A25FA0
		Ram Offset 0x184a26ba0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__1_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8920
		Ram Offset 0x1800c9520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: correctDynamicBodyTransforms
			Type: ProjectM.CorrectDynamicBodyTransforms
			Default Value: 
		Parameter 1:
			Name: entityMatrixBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.EntityMatrixElement>
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04A25D00
		Ram Offset 0x184a26900
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A26110
		Ram Offset 0x184a26d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000010AC$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A25CB0
		Ram Offset 0x184a268b0
		Virtual Method Slot: 65535
