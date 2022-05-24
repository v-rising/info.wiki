Type: ProjectM.UI.ItemSetInfo:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: SetName
		Type: ProjectM.AssetGuid
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ItemList
		Type: System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<ProjectM.AssetGuid,System.Boolean>>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: BonusList
		Type: System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<ProjectM.DescriptionWrapper,System.Int32>>
		Offset in Defining Type: 0x18
		Has Default: False
