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
		File Offset 0x02BDFB80
		Ram Offset 0x182be0d80
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02BDFBE0
		Ram Offset 0x182be0de0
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
		File Offset 0x02BDF780
		Ram Offset 0x182be0980
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForAddAllowJumpDuringCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BDFED0
		Ram Offset 0x182be10d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRemoveAllowJumpDuringCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02BE0030
		Ram Offset 0x182be1230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_AddAllowJumpDuringCast_RunWithoutJobSystem_00000111$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BDF6E0
		Ram Offset 0x182be08e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RemoveAllowJumpDuringCast_RunWithoutJobSystem_0000011A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BDF730
		Ram Offset 0x182be0930
		Virtual Method Slot: 65535
