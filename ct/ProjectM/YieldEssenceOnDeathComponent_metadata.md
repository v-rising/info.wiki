Type: ProjectM.YieldEssenceOnDeathComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: EssenceAssetSettings
		Type: ProjectM.Essence_StatsSettings_Asset
		Offset in Defining Type: 0x18
		Has Default: False

	Field: EssenceStatsType
		Type: ProjectM.XPBaseType
		Offset in Defining Type: 0x20
		Has Default: False

	Field: EssenceSplitAreaRadius
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: OverrideEssence
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OverrideStaticEssence
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: EssenceItemType
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0272BE90
		Ram Offset 0x18272d090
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
		File Offset 0x0272C130
		Ram Offset 0x18272d330
		Virtual Method Slot: 65535
