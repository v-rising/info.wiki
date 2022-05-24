Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.CastleBuilding.CastleBuildingAttachmentBuffComponent/WhenMatchesTypesDatas

	Field: ApplyOn
		Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffApplyOn
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BuffPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: WhenMatchesTypes
		Type: ProjectM.CastleBuilding.CastleBuildingAttachmentBuffComponent/WhenMatchesTypesDatas
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DFF530
		Ram Offset 0x181e00730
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
