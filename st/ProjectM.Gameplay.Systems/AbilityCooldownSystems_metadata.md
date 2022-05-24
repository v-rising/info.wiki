Type: ProjectM.AbilityCooldownSystems:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AbilityCooldownSystems/<>c__DisplayClass4_0
		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges
		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown
		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _AbilityGroupComboActiveToRemove
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>UpdateCharges_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>UpdateCharges_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>UpdateGlobalCooldown_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>UpdateGlobalCooldown_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>ComboStateReset_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>ComboStateReset_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0121D040
		Ram Offset 0x18121dc40
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0121D0D0
		Ram Offset 0x18121dcd0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0121D130
		Ram Offset 0x18121dd30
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
		File Offset 0x0121C9A0
		Ram Offset 0x18121d5a0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForUpdateCharges_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0121D830
		Ram Offset 0x18121e430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateGlobalCooldown_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0121DA00
		Ram Offset 0x18121e600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForComboStateReset_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0121D660
		Ram Offset 0x18121e260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_UpdateCharges_RunWithoutJobSystem_000001B6$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0121C900
		Ram Offset 0x18121d500
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateGlobalCooldown_RunWithoutJobSystem_000001BF$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0121C950
		Ram Offset 0x18121d550
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ComboStateReset_RunWithoutJobSystem_000001C8$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0121C8B0
		Ram Offset 0x18121d4b0
		Virtual Method Slot: 65535
