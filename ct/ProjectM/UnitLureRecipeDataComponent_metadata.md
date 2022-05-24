Type: ProjectM.UnitLureRecipeDataComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.UnitLureRecipeDataComponent/LureRequirement

	Field: Requirements
		Type: ProjectM.UnitLureRecipeDataComponent/LureRequirement[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: LureDuration
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC3680
		Ram Offset 0x181dc4880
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
		File Offset 0x01DC3840
		Ram Offset 0x181dc4a40
		Virtual Method Slot: 65535
