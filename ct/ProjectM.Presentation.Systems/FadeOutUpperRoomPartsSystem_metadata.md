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
		File Offset 0x02D55350
		Ram Offset 0x182d56550
		Virtual Method Slot: 5

	Method: SetFadeOutMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC8780
		Ram Offset 0x180cc9980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: ProjectM.Presentation.FadeOutModeEnum
			Default Value: 
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D55430
		Ram Offset 0x182d56630
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D55470
		Ram Offset 0x182d56670
		Virtual Method Slot: 13

	Method: SetFadeout:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D55820
		Ram Offset 0x182d56a20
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02D551D0
		Ram Offset 0x182d563d0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForFadeOutUpperRoomParts_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D558F0
		Ram Offset 0x182d56af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 