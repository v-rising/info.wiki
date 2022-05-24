Type: ProjectM.Behaviours.AiAbilityHelpers:
	Base Class: 
		System.ValueType

	Interfaces:

	Method: TryGetAbilityGroupStateEntity:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x0268B640
		Ram Offset 0x18268c840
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
		File Offset 0x0268BA30
		Ram Offset 0x18268cc30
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
		File Offset 0x0268BC10
		Ram Offset 0x18268ce10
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
		File Offset 0x0268AF40
		Ram Offset 0x18268c140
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
		File Offset 0x0268B1C0
		Ram Offset 0x18268c3c0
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
		File Offset 0x0268B7E0
		Ram Offset 0x18268c9e0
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
		File Offset 0x0268B960
		Ram Offset 0x18268cb60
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
		File Offset 0x0268BB60
		Ram Offset 0x18268cd60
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
		File Offset 0x0268ADA0
		Ram Offset 0x18268bfa0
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
		File Offset 0x0268B470
		Ram Offset 0x18268c670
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