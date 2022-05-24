Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ChangeKnockbackResistanceDuringCast_Shared/<>c__DisplayClass2_0
		ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast
		ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast

	Field: _ModificationSystem
		Type: ProjectM.ModificationSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>CreateChangeKnockbackResistanceDuringCast_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>CreateChangeKnockbackResistanceDuringCast_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>RemoveChangeKnockbackResistanceDuringCast_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>RemoveChangeKnockbackResistanceDuringCast_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010E1E70
		Ram Offset 0x1810e2a70
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010E1ED0
		Ram Offset 0x1810e2ad0
		Virtual Method Slot: 13

	Method: DisableModification:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010E1830
		Ram Offset 0x1810e2430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: abilityEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: characterEntity
			Type: Unity.Entities.Entity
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
		File Offset 0x010E1A70
		Ram Offset 0x1810e2670
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCreateChangeKnockbackResistanceDuringCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010E2230
		Ram Offset 0x1810e2e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRemoveChangeKnockbackResistanceDuringCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010E2390
		Ram Offset 0x1810e2f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast_RunWithoutJobSystem_00000298$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010E19D0
		Ram Offset 0x1810e25d0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast_RunWithoutJobSystem_000002A1$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010E1A20
		Ram Offset 0x1810e2620
		Virtual Method Slot: 65535
