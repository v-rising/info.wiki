Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/<>c__DisplayClass6_0
		ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _ModificationSystem
		Type: ProjectM.ModificationSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ToAdd
		Type: Unity.Collections.NativeList`1<ProjectM.ReplaceAbilityOnSlotWhenMountedBuff_Shared/ToModifyData>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ToRemove
		Type: Unity.Collections.NativeList`1<ProjectM.ReplaceAbilityOnSlotWhenMountedBuff_Shared/ToModifyData>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Method: AddToRemove:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x024911E0
		Ram Offset 0x1824923e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuff_Shared/ToModifyData
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x024919D0
		Ram Offset 0x182492bd0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02491A90
		Ram Offset 0x182492c90
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02491AE0
		Ram Offset 0x182492ce0
		Virtual Method Slot: 13

	Method: ApplyModifications:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02491230
		Ram Offset 0x182492430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuff_Shared/ToModifyData
			Default Value: 
		Parameter 1:
			Name: ecb
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 2:
			Name: modificationStruct
			Type: ProjectM.ModificationStructure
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
		File Offset 0x02491730
		Ram Offset 0x182492930
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02491F90
		Ram Offset 0x182493190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000D22$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024916E0
		Ram Offset 0x1824928e0
		Virtual Method Slot: 65535
