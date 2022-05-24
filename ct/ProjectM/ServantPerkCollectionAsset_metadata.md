Type: ProjectM.ServantPerkCollectionAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Nested Types:
		ProjectM.ServantPerkCollectionAsset/FactionPerk_Editor
		ProjectM.ServantPerkCollectionAsset/BloodTypePerk_Editor

	Field: FactionPerks
		Type: ProjectM.ServantPerkCollectionAsset/FactionPerk_Editor[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BloodTypePerks
		Type: ProjectM.ServantPerkCollectionAsset/BloodTypePerk_Editor[]
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E59A20
		Ram Offset 0x181e5ac20
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01365130
		Ram Offset 0x181366330
		Virtual Method Slot: 65535
