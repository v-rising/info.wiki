Type: ProjectM.ModifyMovementDuringCastComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: MovementSpeedMultiplier
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: InDuration
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Duration
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OutDuration
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CE9170
		Ram Offset 0x184ce9d70
		Virtual Method Slot: 4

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
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
