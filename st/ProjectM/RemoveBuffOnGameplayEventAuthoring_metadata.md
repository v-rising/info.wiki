Type: ProjectM.RemoveBuffOnGameplayEventAuthoring:
	Base Class: 
		ProjectM.OnGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.RemoveBuffOnGameplayEventAuthoring/BuffsArray
		ProjectM.RemoveBuffOnGameplayEventAuthoring/BuffCategoriesArray

	Field: Conditional
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: BuffTarget
		Type: ProjectM.RemoveBuffTarget
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Buffs
		Type: ProjectM.RemoveBuffOnGameplayEventAuthoring/BuffsArray
		Offset in Defining Type: 0x40
		Has Default: False

	Field: BuffCategories
		Type: ProjectM.RemoveBuffOnGameplayEventAuthoring/BuffCategoriesArray
		Offset in Defining Type: 0x48
		Has Default: False

	Field: IncludeSelf
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A01FB0
		Ram Offset 0x184a02bb0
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
	Method: GetHeaderName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04A02310
		Ram Offset 0x184a02f10
		Virtual Method Slot: 8

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
