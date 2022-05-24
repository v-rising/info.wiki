Type: ProjectM.GetOwnerTranslationOnSpawnComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.GetOwnerTranslationOnSpawnComponent/GetTranslationSource

	Field: SpawnOffset
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TranslationSource
		Type: ProjectM.GetOwnerTranslationOnSpawnComponent/GetTranslationSource
		Offset in Defining Type: 0x24
		Has Default: False

	Field: SnapToGround
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01997800
		Ram Offset 0x181998400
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
