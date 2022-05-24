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
		File Offset 0x00D4CE10
		Ram Offset 0x180d4da10
		Virtual Method Slot: 65535

	Method: TryGetCurveData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013CA020
		Ram Offset 0x1813cac20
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
		File Offset 0x013C9A90
		Ram Offset 0x1813ca690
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
		File Offset 0x013C9E00
		Ram Offset 0x1813caa00
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x013C9E60
		Ram Offset 0x1813caa60
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x013C9EA0
		Ram Offset 0x1813caaa0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x013C9B80
		Ram Offset 0x1813ca780
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x013CA080
		Ram Offset 0x1813cac80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000A8A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C9B30
		Ram Offset 0x1813ca730
		Virtual Method Slot: 65535
