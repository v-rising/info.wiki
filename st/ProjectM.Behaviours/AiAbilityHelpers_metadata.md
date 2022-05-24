Type: ProjectM.Behaviours.AiAbilityHelpers:
	Base Class: 
		System.ValueType

	Interfaces:

	Method: TryGetAbilityGroupStateEntity:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00EA1DC0
		Ram Offset 0x180ea29c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: abilityIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: getAbilityGroupSlot
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot>
			Default Value: 
		Parameter 3:
			Name: getAbilityGroupSlotBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 4:
			Name: result
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetAbilityStateBuffer:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00EA21B0
		Ram Offset 0x180ea2db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: abilityIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: getAbilityGroupSlot
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot>
			Default Value: 
		Parameter 3:
			Name: getAbilityStateBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.AbilityStateBuffer>
			Default Value: 
		Parameter 4:
			Name: getAbilityGroupSlotBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 5:
			Name: result
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer>
			Default Value: 
	Method: TryGetPreviousAbilityStateEntity:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00EA2390
		Ram Offset 0x180ea2f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: abilityIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: getAbilityGroupComboState
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupComboState>
			Default Value: 
		Parameter 3:
			Name: getAbilityGroupSlot
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot>
			Default Value: 
		Parameter 4:
			Name: getAbilityGroupSlotBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 5:
			Name: getAbilityStateBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.AbilityStateBuffer>
			Default Value: 
		Parameter 6:
			Name: result
			Type: Unity.Entities.Entity
			Default Value: 
	Method: IsAbilityOnCooldown:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00EA16C0
		Ram Offset 0x180ea22c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: abilityIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: getAbilityGroupSlot
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot>
			Default Value: 
		Parameter 3:
			Name: getAbilityCooldownState
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityCooldownState>
			Default Value: 
		Parameter 4:
			Name: getAbilityGroupSlotBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 5:
			Name: getAbilityStateBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.AbilityStateBuffer>
			Default Value: 
		Parameter 6:
			Name: elapsedTime
			Type: System.Double
			Default Value: 
	Method: SetAbilityCooldown:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00EA1940
		Ram Offset 0x180ea2540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: abilityIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: getAbilityGroupSlot
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot>
			Default Value: 
		Parameter 3:
			Name: getAbilityCooldownState
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityCooldownState>
			Default Value: 
		Parameter 4:
			Name: getAbilityGroupSlotBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 5:
			Name: getAbilityStateBuffer
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.AbilityStateBuffer>
			Default Value: 
		Parameter 6:
			Name: cooldown
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: elapsedTime
			Type: System.Double
			Default Value: 
	Method: TryGetAbilityGroupStateEntity:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00EA1F60
		Ram Offset 0x180ea2b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: abilityIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: result
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetAbilityStateBuffer:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00EA20E0
		Ram Offset 0x180ea2ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: abilityIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: result
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer>
			Default Value: 
	Method: TryGetCurrentAbilityStateEntity:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00EA22E0
		Ram Offset 0x180ea2ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: abilityIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: result
			Type: Unity.Entities.Entity
			Default Value: 
	Method: IsAbilityOnCooldown:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00EA1520
		Ram Offset 0x180ea2120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: abilityIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: elapsedTime
			Type: System.Double
			Default Value: 
	Method: SetAbilityCooldown:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00EA1BF0
		Ram Offset 0x180ea27f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: abilityIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: cooldown
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: elapsedTime
			Type: System.Double
			Default Value: 