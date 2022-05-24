Type: ProjectM.AmplifyBuffComponent:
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

	Field: Amplify
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0492D460
		Ram Offset 0x18492e060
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
		File Offset 0x0492D4F0
		Ram Offset 0x18492e0f0
		Virtual Method Slot: 65535
