Type: ProjectM.CreateGameplayEventOnAbilityTriggerAuthoring:
	Base Class: 
		ProjectM.CreateGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Type
		Type: ProjectM.AbilityTriggerEventType
		Offset in Defining Type: 0x28
		Has Default: False

	Field: AbilityTypes
		Type: ProjectM.AbilityTypeFlag
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: AbilityPrefabTargets
		Type: ProjectM.WeakAssetReference`1<ProjectM.AbilityComponent>[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Conditional
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024897B0
		Ram Offset 0x18248a9b0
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
		File Offset 0x02489A20
		Ram Offset 0x18248ac20
		Virtual Method Slot: 65535
