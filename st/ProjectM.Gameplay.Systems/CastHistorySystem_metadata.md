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
		File Offset 0x010E0540
		Ram Offset 0x1810e1140
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010E0590
		Ram Offset 0x1810e1190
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
		File Offset 0x010DFD20
		Ram Offset 0x1810e0920
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010E0D70
		Ram Offset 0x1810e1970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010E0ED0
		Ram Offset 0x1810e1ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRemoveOldCasts_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010E1030
		Ram Offset 0x1810e1c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForClearOnReturn_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010E0C10
		Ram Offset 0x1810e1810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000005A7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010DFC30
		Ram Offset 0x1810e0830
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000005B0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010DFC80
		Ram Offset 0x1810e0880
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RemoveOldCasts_RunWithoutJobSystem_000005B9$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010DFCD0
		Ram Offset 0x1810e08d0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ClearOnReturn_RunWithoutJobSystem_000005C2$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010DFBE0
		Ram Offset 0x1810e07e0
		Virtual Method Slot: 65535
