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
		File Offset 0x029D3B80
		Ram Offset 0x1829d4d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: faction
			Type: ProjectM.Faction
			Default Value: 
	Method: IsNeutralTowards:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x029D3CA0
		Ram Offset 0x1829d4ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: faction
			Type: ProjectM.Faction
			Default Value: 
	Method: IsHostileTowards:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x029D3C10
		Ram Offset 0x1829d4e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: faction
			Type: ProjectM.Faction
			Default Value: 
	Method: HasRelationTowards:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x029D3AC0
		Ram Offset 0x1829d4cc0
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
		File Offset 0x029D3B20
		Ram Offset 0x1829d4d20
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
		File Offset 0x029D3990
		Ram Offset 0x1829d4b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: relation
			Type: ProjectM.FactionRelation
			Default Value: 