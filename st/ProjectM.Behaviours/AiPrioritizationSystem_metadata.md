Type: ProjectM.AiPrioritizationSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AiPrioritizationSystem/Entry
		ProjectM.AiPrioritizationSystem/<>c__DisplayClass16_0
		ProjectM.AiPrioritizationSystem/<>c__DisplayClass17_0
		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization
		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Sort
		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_CreateSliceAndSetUpdated
		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0

	Static Field: HIGH_PRIO_DISTANCE_SQ
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 400

	Static Field: HIGH_PRIO_DISTANCE
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 20

	Static Field: ULTRA_HIGH_PRIORITY
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1000

	Static Field: HIGH_PRIORITY
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: LOW_PRIORITY
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Field: _UserActivityGridSystem
		Type: ProjectM.Network.UserActivityGridSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _AiDebugEnabledAccessor
		Type: SingletonAccessor`1<ProjectM.AiDebugEnabled>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _List
		Type: Unity.Collections.NativeList`1<ProjectM.AiPrioritizationSystem/Entry>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Slice
		Type: Unity.Collections.NativeSlice`1<ProjectM.AiPrioritizationSystem/Entry>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: FrameSkip_LastUpdatedFrame
		Type: System.Int32
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>Prioritization_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>Prioritization_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>Sort_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>CreateSliceAndSetUpdated_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>DoDebugOnlyStuff_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>DoDebugOnlyStuff_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _SingletonEntityQuery_ServerDebugViewData_1
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _SingletonEntityQuery_ServerDebugViewData_2
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EA3A20
		Ram Offset 0x180ea4620
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EA3AF0
		Ram Offset 0x180ea46f0
		Virtual Method Slot: 9

	Method: GetEntitiesAsync:
		Accessibility: Public
		Return Type: Unity.Collections.NativeSlice`1<ProjectM.AiPrioritizationSystem/Entry>
		File Offset 0x00EA3290
		Ram Offset 0x180ea3e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: AddInputJobHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EA30B0
		Ram Offset 0x180ea3cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: GetEntities:
		Accessibility: Public
		Return Type: Unity.Collections.NativeSlice`1<ProjectM.AiPrioritizationSystem/Entry>
		File Offset 0x00EA32E0
		Ram Offset 0x180ea3ee0
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00EA3B30
		Ram Offset 0x180ea4730
		Virtual Method Slot: 13

	Method: DoDebugOnlyStuff:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EA3120
		Ram Offset 0x180ea3d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: list
			Type: Unity.Collections.NativeList`1<ProjectM.AiPrioritizationSystem/Entry>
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
		File Offset 0x00EA3480
		Ram Offset 0x180ea4080
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForPrioritization_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EA4380
		Ram Offset 0x180ea4f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDoDebugOnlyStuff_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00EA41F0
		Ram Offset 0x180ea4df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Prioritization_RunWithoutJobSystem_00000079$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EA33E0
		Ram Offset 0x180ea3fe0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_Sort_RunWithoutJobSystem_00000081$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EA3430
		Ram Offset 0x180ea4030
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateSliceAndSetUpdated_RunWithoutJobSystem_00000087$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EA3340
		Ram Offset 0x180ea3f40
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0_RunWithoutJobSystem_0000008E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EA3390
		Ram Offset 0x180ea3f90
		Virtual Method Slot: 65535
