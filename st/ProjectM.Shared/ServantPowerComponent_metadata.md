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
		File Offset 0x01538B30
		Ram Offset 0x181539730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: asset
			Type: ProjectM.Unit_StatsSettings_Asset
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01538D90
		Ram Offset 0x181539990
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
		File Offset 0x01538E80
		Ram Offset 0x181539a80
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
