Type: ProjectM.HealingBuffComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: HealingPerSecond
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: AffectRecovery
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9FDA0
		Ram Offset 0x181fa0fa0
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
		File Offset 0x01F9FE20
		Ram Offset 0x181fa1020
		Virtual Method Slot: 65535
