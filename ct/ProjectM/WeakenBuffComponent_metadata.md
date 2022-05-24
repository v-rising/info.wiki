Type: ProjectM.WeakenBuffComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: StackIncrease
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: StackIncreaseModifier
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Weaken
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027269A0
		Ram Offset 0x182727ba0
		Virtual Method Slot: 6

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
		File Offset 0x022C69E0
		Ram Offset 0x1822c7be0
		Virtual Method Slot: 65535
