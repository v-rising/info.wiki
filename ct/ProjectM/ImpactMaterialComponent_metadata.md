Type: ProjectM.ImpactMaterialComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Type
		Type: ProjectM.Sequencer.ImpactMaterialType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Offset
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: PlayOnSelf
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295EFA0
		Ram Offset 0x1829601a0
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
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
