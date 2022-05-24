Type: ProjectM.CastHistorySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.CastHistorySystem/<>c__DisplayClass2_0
		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts
		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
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

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>RemoveOldCasts_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>RemoveOldCasts_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>ClearOnReturn_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>ClearOnReturn_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029423E0
		Ram Offset 0x1829435e0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02942430
		Ram Offset 0x182943630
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
		File Offset 0x02941BC0
		Ram Offset 0x182942dc0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02942C10
		Ram Offset 0x182943e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02942D70
		Ram Offset 0x182943f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRemoveOldCasts_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02942ED0
		Ram Offset 0x1829440d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForClearOnReturn_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02942AB0
		Ram Offset 0x182943cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000005A7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02941AD0
		Ram Offset 0x182942cd0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000005B0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02941B20
		Ram Offset 0x182942d20
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RemoveOldCasts_RunWithoutJobSystem_000005B9$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02941B70
		Ram Offset 0x182942d70
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ClearOnReturn_RunWithoutJobSystem_000005C2$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02941A80
		Ram Offset 0x182942c80
		Virtual Method Slot: 65535
