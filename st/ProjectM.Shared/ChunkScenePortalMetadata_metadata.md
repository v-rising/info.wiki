Type: ProjectM.ChunkScenePortalMetadata:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Nested Types:
		ProjectM.ChunkScenePortalMetadata/Portal

	Static Field: MaxPortals
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Field: Portal0
		Type: ProjectM.ChunkScenePortalMetadata/Portal
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Portal1
		Type: ProjectM.ChunkScenePortalMetadata/Portal
		Offset in Defining Type: 0x54
		Has Default: False

	Field: Portal2
		Type: ProjectM.ChunkScenePortalMetadata/Portal
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: Portal3
		Type: ProjectM.ChunkScenePortalMetadata/Portal
		Offset in Defining Type: 0xFC
		Has Default: False

	Method: get_Item:
		Accessibility: Public
		Return Type: ProjectM.ChunkScenePortalMetadata/Portal
		File Offset 0x013BCD30
		Ram Offset 0x1813bd930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: set_Item:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013BCEA0
		Ram Offset 0x1813bdaa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: value
			Type: ProjectM.ChunkScenePortalMetadata/Portal
			Default Value: 