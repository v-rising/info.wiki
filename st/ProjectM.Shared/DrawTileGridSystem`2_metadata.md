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
		File Offset 0x0171A620
		Ram Offset 0x18171b220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: additionalComponents
			Type: Unity.Entities.ComponentType[]
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0171ACA0
		Ram Offset 0x18171b8a0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0171BB40
		Ram Offset 0x18171c740
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0171DEB0
		Ram Offset 0x18171eab0
		Virtual Method Slot: 13

	Method: CreateDrawGridJob:
		Accessibility: Family
		Return Type: ProjectM.DrawTileGridJob`1<TShowTileGrid>
		File Offset 0x01719DB0
		Ram Offset 0x18171a9b0
		Virtual Method Slot: 65535

	Method: OnCreateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 14

	Method: OnDestroyDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 15

	Method: OnUpdateDrawGridSystem:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010B78A0
		Ram Offset 0x1810b84a0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x004C5330
		Ram Offset 0x1804c5f30
		Virtual Method Slot: 4
