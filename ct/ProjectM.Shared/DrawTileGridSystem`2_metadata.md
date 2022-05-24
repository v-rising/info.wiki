Type: ProjectM.DrawTileGridSystem`2:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _NewPreviewQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _CleanupPreviewQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x0
		Has Default: False

	Field: DrawGridSettings
		Type: ProjectM.DrawGrid
		Offset in Defining Type: 0x0
		Has Default: False

	Method: GetDrawQuery:
		Accessibility: Family
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x032BC4A0
		Ram Offset 0x1832bd6a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: additionalComponents
			Type: Unity.Entities.ComponentType[]
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x032BCB20
		Ram Offset 0x1832bdd20
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x032BD9C0
		Ram Offset 0x1832bebc0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x032BFD30
		Ram Offset 0x1832c0f30
		Virtual Method Slot: 13

	Method: CreateDrawGridJob:
		Accessibility: Family
		Return Type: ProjectM.DrawTileGridJob`1<TShowTileGrid>
		File Offset 0x032BBC30
		Ram Offset 0x1832bce30
		Virtual Method Slot: 65535

	Method: OnCreateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 14

	Method: OnDestroyDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 15

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01C5D330
		Ram Offset 0x181c5e530
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x017FBC50
		Ram Offset 0x1817fce50
		Virtual Method Slot: 4
