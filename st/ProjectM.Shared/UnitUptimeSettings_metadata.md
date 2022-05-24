Type: ProjectM.UnitUptimeSettings:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Field: ActiveTimeSpace
		Type: ProjectM.TimeSpace
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ActiveHoursDuration
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ActivePercentage
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RespawnVariancePercentage
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: AllowedSpawnTimes
		Type: ProjectM.DayTimeSpanSettings
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: get_PrefabGuid:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00FE41B0
		Ram Offset 0x180fe4db0
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: ProjectM.UnitUptimeSetting
		File Offset 0x00FE40D0
		Ram Offset 0x180fe4cd0
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FE3E90
		Ram Offset 0x180fe4a90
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
		File Offset 0x00FE4190
		Ram Offset 0x180fe4d90
		Virtual Method Slot: 65535
