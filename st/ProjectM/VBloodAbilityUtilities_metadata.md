Type: ProjectM.VBloodAbilityUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: TryApplyVBloodAbility:
		Accessibility: Public
		Return Type: ProjectM.ApplyVBloodAbilityResult
		File Offset 0x04A8ABF0
		Ram Offset 0x184a8b7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.SystemBase
			Default Value: 
		Parameter 1:
			Name: prefabMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: ability
			Type: ProjectM.UnlockedAbilityElement
			Default Value: 
		Parameter 4:
			Name: applyType
			Type: ProjectM.VBloodAbilityApplyType
			Default Value: 0
		Parameter 5:
			Name: primarySlot
			Type: System.Boolean
			Default Value: True
	Method: TryApplyVBloodAbility:
		Accessibility: Public
		Return Type: ProjectM.ApplyVBloodAbilityResult
		File Offset 0x04A8AC30
		Ram Offset 0x184a8b830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.SystemBase
			Default Value: 
		Parameter 1:
			Name: prefabMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: abilityGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: applyType
			Type: ProjectM.VBloodAbilityApplyType
			Default Value: 0
		Parameter 5:
			Name: primarySlot
			Type: System.Boolean
			Default Value: True
	Method: InstantiateBuff:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A8AAE0
		Ram Offset 0x184a8b6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.SystemBase
			Default Value: 
		Parameter 1:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: buffPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: abilityGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: slotId
			Type: System.Int32
			Default Value: 
	Method: InstantiateBuff:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A8A7C0
		Ram Offset 0x184a8b3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.SystemBase
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 2:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: buffPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: abilityGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 5:
			Name: slotId
			Type: System.Int32
			Default Value: 