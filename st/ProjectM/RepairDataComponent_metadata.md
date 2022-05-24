Type: ProjectM.RepairDataComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.RepairDataComponent/RepairRequirement

	Field: Requirements
		Type: ProjectM.RepairDataComponent/RepairRequirement[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RepairDuration
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A02F80
		Ram Offset 0x184a03b80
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
		File Offset 0x04787A40
		Ram Offset 0x184788640
		Virtual Method Slot: 65535
