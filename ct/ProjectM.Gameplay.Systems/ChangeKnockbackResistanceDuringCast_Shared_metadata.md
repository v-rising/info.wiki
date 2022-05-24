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
		File Offset 0x02943D10
		Ram Offset 0x182944f10
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02943D70
		Ram Offset 0x182944f70
		Virtual Method Slot: 13

	Method: DisableModification:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029436D0
		Ram Offset 0x1829448d0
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02943910
		Ram Offset 0x182944b10
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCreateChangeKnockbackResistanceDuringCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029440D0
		Ram Offset 0x1829452d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRemoveChangeKnockbackResistanceDuringCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02944230
		Ram Offset 0x182945430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast_RunWithoutJobSystem_00000298$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02943870
		Ram Offset 0x182944a70
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast_RunWithoutJobSystem_000002A1$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029438C0
		Ram Offset 0x182944ac0
		Virtual Method Slot: 65535
