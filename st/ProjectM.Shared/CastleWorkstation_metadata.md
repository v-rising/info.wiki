Type: ProjectM.CastleWorkstation:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: MatchingFloorType
		Type: ProjectM.CastleBuilding.CastleFloorTypes
		Offset in Defining Type: 0x0
		Has Default: False

	Field: BonusServantType
		Type: ProjectM.ServantType
		Offset in Defining Type: 0x4
		Has Default: False

	Field: WorkstationLevel
		Type: ProjectM.WorkstationLevel
		Offset in Defining Type: 0x8
		Has Default: False

	Method: GetProgressSpeedMultiplier:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00FBECD0
		Ram Offset 0x180fbf8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bonuses
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer>
			Default Value: 
		Parameter 1:
			Name: stationBonusLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.StationBonusData>
			Default Value: 
		Parameter 2:
			Name: hasBloodSource
			Type: System.Boolean
			Default Value: 
	Method: HasBloodEssence:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FBEFC0
		Ram Offset 0x180fbfbc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bonuses
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer>
			Default Value: 
		Parameter 1:
			Name: stationBonusLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.StationBonusData>
			Default Value: 
		Parameter 2:
			Name: hasBloodSource
			Type: System.Boolean
			Default Value: 
	Method: GetResourceRequirementsMultiplier:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00FBEE10
		Ram Offset 0x180fbfa10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bonuses
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer>
			Default Value: 
		Parameter 1:
			Name: stationBonusLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.StationBonusData>
			Default Value: 
		Parameter 2:
			Name: hasBloodSource
			Type: System.Boolean
			Default Value: 