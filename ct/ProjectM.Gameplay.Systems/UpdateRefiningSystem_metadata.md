Type: ProjectM.UpdateRefiningSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UpdateRefiningSystem/ToFinishData
		ProjectM.UpdateRefiningSystem/<>c__DisplayClass5_0
		ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_UpdateRefining

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ToFinish
		Type: Unity.Collections.NativeQueue`1<ProjectM.UpdateRefiningSystem/ToFinishData>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>UpdateRefining_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>UpdateRefining_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02902E90
		Ram Offset 0x182904090
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02902F40
		Ram Offset 0x182904140
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02902F80
		Ram Offset 0x182904180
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
		File Offset 0x02902CB0
		Ram Offset 0x182903eb0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02903770
		Ram Offset 0x182904970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateRefining_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02903980
		Ram Offset 0x182904b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000CF5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02902C10
		Ram Offset 0x182903e10
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateRefining_RunWithoutJobSystem_00000CFE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02902C60
		Ram Offset 0x182903e60
		Virtual Method Slot: 65535
