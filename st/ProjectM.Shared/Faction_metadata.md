Type: ProjectM.Faction:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Data
		Type: Unity.Entities.BlobAssetReference`1<ProjectM.FactionBlobAsset>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: IsFriendlyTowards:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B167E0
		Ram Offset 0x184b173e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: faction
			Type: ProjectM.Faction
			Default Value: 
	Method: IsNeutralTowards:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B16900
		Ram Offset 0x184b17500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: faction
			Type: ProjectM.Faction
			Default Value: 
	Method: IsHostileTowards:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B16870
		Ram Offset 0x184b17470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: faction
			Type: ProjectM.Faction
			Default Value: 
	Method: HasRelationTowards:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B16720
		Ram Offset 0x184b17320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: relation
			Type: ProjectM.FactionRelation
			Default Value: 
		Parameter 1:
			Name: faction
			Type: ProjectM.Faction
			Default Value: 
	Method: HasRelationTowards:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B16780
		Ram Offset 0x184b17380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: relation
			Type: ProjectM.FactionEnum
			Default Value: 
		Parameter 1:
			Name: faction
			Type: ProjectM.Faction
			Default Value: 
	Method: GetRelation:
		Accessibility: Public
		Return Type: ProjectM.FactionEnum
		File Offset 0x04B165F0
		Ram Offset 0x184b171f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: relation
			Type: ProjectM.FactionRelation
			Default Value: 