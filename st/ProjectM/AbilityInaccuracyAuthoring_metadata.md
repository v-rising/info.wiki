Type: ProjectM.AbilityInaccuracyAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: OnlyOnMovingTargets
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Type
		Type: ProjectM.AbilityInaccuracyType
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: MaxDegrees
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MinDistance
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: MaxDistance
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04947390
		Ram Offset 0x184947f90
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
		File Offset 0x01CB6450
		Ram Offset 0x181cb7050
		Virtual Method Slot: 65535
