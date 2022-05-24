Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AbilityAllowJumpDuringCastSystem_Shared/<>c__DisplayClass2_0
		ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast
		ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast

	Field: _ModificationSystem
		Type: ProjectM.ModificationSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>AddAllowJumpDuringCast_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>AddAllowJumpDuringCast_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>RemoveAllowJumpDuringCast_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>RemoveAllowJumpDuringCast_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01216240
		Ram Offset 0x181216e40
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012162A0
		Ram Offset 0x181216ea0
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
		File Offset 0x01215E40
		Ram Offset 0x181216a40
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForAddAllowJumpDuringCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01216590
		Ram Offset 0x181217190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRemoveAllowJumpDuringCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x012166F0
		Ram Offset 0x1812172f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_AddAllowJumpDuringCast_RunWithoutJobSystem_00000111$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01215DA0
		Ram Offset 0x1812169a0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RemoveAllowJumpDuringCast_RunWithoutJobSystem_0000011A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01215DF0
		Ram Offset 0x1812169f0
		Virtual Method Slot: 65535
