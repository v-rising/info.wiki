Type: ProjectM.MissionDataAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Field: Name
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Description
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Icon
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Perks
		Type: System.Collections.Generic.List`1<ProjectM.PerkDataAsset>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: DropTable
		Type: ProjectM.DropTableDataAsset
		Offset in Defining Type: 0x48
		Has Default: False

	Field: AlwaysUnlocked
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Field: MissionDifficulty
		Type: System.Int32
		Offset in Defining Type: 0x54
		Has Default: False

	Field: ServantSlots
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x60
		Has Default: False

	Method: get_GuidHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02F045E0
		Ram Offset 0x182f057e0
		Virtual Method Slot: 65535

	Method: GetPrefabGUID:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x02F045E0
		Ram Offset 0x182f057e0
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02F04180
		Ram Offset 0x182f05380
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
