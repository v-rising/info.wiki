Type: ProjectM.Presentation.FadeOutUpperRoomPartsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Presentation.FadeOutUpperRoomPartsSystem/<>c__DisplayClass6_0
		ProjectM.Presentation.FadeOutUpperRoomPartsSystem/ProjectM.Presentation.<>c__DisplayClass_FadeOutUpperRoomParts

	Field: _CheckedEntities
		Type: Unity.Collections.NativeHashSet`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TileModelSpatialLookupMap
		Type: ProjectM.Tiles.TileModelSpatialLookupMap
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _FadeOutMode
		Type: ProjectM.Presentation.FadeOutModeEnum
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>FadeOutUpperRoomParts_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0140E350
		Ram Offset 0x18140ef50
		Virtual Method Slot: 5

	Method: SetFadeOutMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00830E10
		Ram Offset 0x180831a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: ProjectM.Presentation.FadeOutModeEnum
			Default Value: 
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0140E430
		Ram Offset 0x18140f030
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0140E470
		Ram Offset 0x18140f070
		Virtual Method Slot: 13

	Method: SetFadeout:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0140E820
		Ram Offset 0x18140f420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkedEntity
			Type: ProjectM.NetworkedEntity
			Default Value: 
		Parameter 1:
			Name: getCanFadeOut
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Presentation.CanFadeOut>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0140E1D0
		Ram Offset 0x18140edd0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForFadeOutUpperRoomParts_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0140E8F0
		Ram Offset 0x18140f4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 