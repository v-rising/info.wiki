Type: ProjectM.AbilityGetters:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Abilities
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.AbilityStateBuffer>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: GroupSlots
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Charges
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityChargesState>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Cooldown
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityCooldownState>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: GroupComboState
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupComboState>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: GroupResetComboState
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupResetComboState>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: IgnoreSettings
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityIgnoreSettings>
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: Priority
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityPriority>
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: GroupSlot
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot>
		Offset in Defining Type: 0x110
		Has Default: False

	Field: State
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityState>
		Offset in Defining Type: 0x130
		Has Default: False

	Field: CastTimeData
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityCastTimeData>
		Offset in Defining Type: 0x150
		Has Default: False

	Field: InterruptData
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityInterruptData>
		Offset in Defining Type: 0x170
		Has Default: False

	Field: EnergyRequirement
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.EnergyRequirement>
		Offset in Defining Type: 0x190
		Has Default: False

	Field: Energy
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Energy>
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: Buff
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff>
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: Buffable
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buffable>
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: EntityInput
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityInput>
		Offset in Defining Type: 0x210
		Has Default: False

	Field: SpawnPrefabOnCast
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.AbilitySpawnPrefabOnCast>
		Offset in Defining Type: 0x230
		Has Default: False

	Field: AbilityCastCondition
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.AbilityCastCondition>
		Offset in Defining Type: 0x258
		Has Default: False

	Field: Team
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team>
		Offset in Defining Type: 0x280
		Has Default: False

	Field: ConditionChecker
		Type: ProjectM.GameplayConditionChecker
		Offset in Defining Type: 0x2A0
		Has Default: False

	Field: TeamChecker
		Type: ProjectM.TeamChecker
		Offset in Defining Type: 0xB48
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.AbilityGetters
		File Offset 0x04944590
		Ram Offset 0x184945190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.SystemBase
			Default Value: 
		Parameter 1:
			Name: cachedTeamsChecked
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: conditionChecker
			Type: ProjectM.GameplayConditionChecker
			Default Value: 