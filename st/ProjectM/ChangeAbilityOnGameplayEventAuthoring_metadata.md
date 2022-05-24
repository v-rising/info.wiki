Type: ProjectM.ChangeAbilityOnGameplayEventAuthoring:
	Base Class: 
		ProjectM.OnGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Conditional
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Target
		Type: ProjectM.ChangeAbilityTarget
		Offset in Defining Type: 0x38
		Has Default: False

	Field: AbilitySlotIndex
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: AbilityGroup
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AEED0
		Ram Offset 0x1849afad0
		Virtual Method Slot: 9

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
