Type: ProjectM.ServantPowerComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.ServantPowerComponent/<>c

	Field: ServantHealthSettings
		Type: ProjectM.Unit_StatsSettings_Asset
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ServantDamageSettings
		Type: ProjectM.Unit_StatsSettings_Asset
		Offset in Defining Type: 0x20
		Has Default: False

	Method: ConvertPowerAsset:
		Accessibility: Private
		Return Type: ProjectM.ServantPowerData
		File Offset 0x02EE1B20
		Ram Offset 0x182ee2d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: asset
			Type: ProjectM.Unit_StatsSettings_Asset
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE1D80
		Ram Offset 0x182ee2f80
		Virtual Method Slot: 6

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
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE1E70
		Ram Offset 0x182ee3070
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
