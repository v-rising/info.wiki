Type: ProjectM.CurveCollectionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.CurveCollectionSystem/<>c__DisplayClass8_0
		ProjectM.CurveCollectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _GuidHashToCurveDataMap
		Type: Unity.Collections.NativeHashMap`2<System.Int32,ProjectM.CurveData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _RegisterCurveQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: get_CurveCollection:
		Accessibility: Public
		Return Type: ProjectM.CurveCollection
		File Offset 0x00E1E1A0
		Ram Offset 0x180e1f3a0
		Virtual Method Slot: 65535

	Method: TryGetCurveData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02D2ACA0
		Ram Offset 0x182d2bea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: curveGuid
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: curveData
			Type: ProjectM.CurveData
			Default Value: 
	Method: EvaluateCurve:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02D2A710
		Ram Offset 0x182d2b910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: curveGuid
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: t
			Type: System.Single
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D2AA80
		Ram Offset 0x182d2bc80
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D2AAE0
		Ram Offset 0x182d2bce0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D2AB20
		Ram Offset 0x182d2bd20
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
		File Offset 0x02D2A800
		Ram Offset 0x182d2ba00
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D2AD00
		Ram Offset 0x182d2bf00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000A8A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D2A7B0
		Ram Offset 0x182d2b9b0
		Virtual Method Slot: 65535
