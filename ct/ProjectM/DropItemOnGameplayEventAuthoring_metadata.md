Type: ProjectM.DropItemOnGameplayEventAuthoring:
	Base Class: 
		ProjectM.OnGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Conditional
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Target
		Type: ProjectM.DropItemTarget
		Offset in Defining Type: 0x38
		Has Default: False

	Field: RandomItem
		Type: System.Boolean
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: RandomItemMaxStacks
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Item
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Stacks
		Type: System.Int32
		Offset in Defining Type: 0x50
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02437D10
		Ram Offset 0x182438f10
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
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
