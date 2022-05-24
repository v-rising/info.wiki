Type: ProjectM.DropTableDataAsset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset
		ProjectM.Shared.IChunkSummaryDataSource

	Nested Types:
		ProjectM.DropTableDataAsset/DropTableEntryItem
		ProjectM.DropTableDataAsset/DropTableEntryGroup

	Field: DropItems
		Type: System.Collections.Generic.List`1<ProjectM.DropTableDataAsset/DropTableEntryItem>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RelicType
		Type: ProjectM.Shared.RelicType
		Offset in Defining Type: 0x20
		Has Default: False

	Field: DropGroups
		Type: System.Collections.Generic.List`1<ProjectM.DropTableDataAsset/DropTableEntryGroup>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SharedDropTables
		Type: System.Collections.Generic.List`1<ProjectM.DropTableDataAsset>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_GuidHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x049DB520
		Ram Offset 0x1849dc120
		Virtual Method Slot: 65535

	Method: GetPrefabGUID:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x049DB520
		Ram Offset 0x1849dc120
		Virtual Method Slot: 65535

	Method: GetAllDropItems:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.DropTableDataAsset/DropTableEntryItem>
		File Offset 0x04A29D80
		Ram Offset 0x184a2a980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: checkedShared
			Type: System.Collections.Generic.List`1<ProjectM.DropTableDataAsset>
			Default Value: 
	Method: GetAllDropGroups:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.DropTableDataAsset/DropTableEntryGroup>
		File Offset 0x04A29B30
		Ram Offset 0x184a2a730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: checkedShared
			Type: System.Collections.Generic.List`1<ProjectM.DropTableDataAsset>
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A29AC0
		Ram Offset 0x184a2a6c0
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: OnValidate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A29FD0
		Ram Offset 0x184a2abd0
		Virtual Method Slot: 65535

	Method: ProjectM.Shared.IChunkSummaryDataSource.FillTree:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

		Parameter 0:
			Name: summary
			Type: ProjectM.Shared.ChunkSummaryBuilder
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535
