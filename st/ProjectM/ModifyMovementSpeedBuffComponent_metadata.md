Type: ProjectM.ModifyMovementSpeedBuffComponent:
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

	Field: MoveSpeed
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MultiplyAdd
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: Curve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CE9330
		Ram Offset 0x184ce9f30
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
		File Offset 0x04CE93F0
		Ram Offset 0x184ce9ff0
		Virtual Method Slot: 65535
