Type: ProjectM.StationMenuHelper:
	Base Class: 
		System.Object

	Interfaces:

	Method: FillBonusData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02390230
		Ram Offset 0x182391430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: castleFloorsLocalizationKeys
			Type: ProjectM.UI.CastleFloorsLocalizationKeys
			Default Value: 
		Parameter 1:
			Name: bonuses
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer>
			Default Value: 
		Parameter 2:
			Name: stationBonusLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.StationBonusData>
			Default Value: 
		Parameter 3:
			Name: managedDataRegistry
			Type: ProjectM.ManagedDataRegistry
			Default Value: 
		Parameter 4:
			Name: castleWorkstation
			Type: ProjectM.CastleWorkstation
			Default Value: 
		Parameter 5:
			Name: bonusDatas
			Type: System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data>
			Default Value: 
		Parameter 6:
			Name: hasBloodSource
			Type: System.Boolean
			Default Value: 