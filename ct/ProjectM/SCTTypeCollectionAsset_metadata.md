Type: ProjectM.UI.SCTTypeCollectionAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Field: DamageDone_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DamageTaken_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ResourceGain_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x28
		Has Default: False

	Field: NeedBetterTool_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x30
		Has Default: False

	Field: NeedExplosives_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MissingMaterials_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x40
		Has Default: False

	Field: RequiresRecipe_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x48
		Has Default: False

	Field: CritDamage_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Healing_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x58
		Has Default: False

	Field: Absorb_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x60
		Has Default: False

	Field: InventoryFull_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x68
		Has Default: False

	Field: HaveEquippedItems_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Generic_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x78
		Has Default: False

	Field: IgniteExtinguished_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x80
		Has Default: False

	Field: BloodEssence_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x88
		Has Default: False

	Field: LocalChat_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x90
		Has Default: False

	Field: CastFailResult_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x98
		Has Default: False

	Field: MAXHeal_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: CannotTeleport_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: PvPProtectedIN_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: PvPProtectedOUT_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: WoodenWall_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: StoneWall_Type
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: NotEnoughBloodManaKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0xE0
		Has Default: False

	Method: get_GuidHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x025CAD90
		Ram Offset 0x1825cbf90
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025CA750
		Ram Offset 0x1825cb950
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: GetPrefabGUID:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x025CAD90
		Ram Offset 0x1825cbf90
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01365130
		Ram Offset 0x181366330
		Virtual Method Slot: 65535
