Type: ProjectM.DestroyWhenNoCharacterNearbyAfterDurationComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: RemoveAfterDuration
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RandomAdditionalDuration
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: MinimumRemoveDurationIfNearby
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049CB730
		Ram Offset 0x1849cc330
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
		File Offset 0x049CB7C0
		Ram Offset 0x1849cc3c0
		Virtual Method Slot: 65535
