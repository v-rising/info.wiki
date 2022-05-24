Type: ProjectM.CastleBuilding.CastleHeart:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: CastleSiegeEndTime
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MinorCastleSiegeEndTime
		Type: System.Double
		Offset in Defining Type: 0x8
		Has Default: False

	Field: LastAnnouncementTime
		Type: System.Double
		Offset in Defining Type: 0x10
		Has Default: False

	Method: CanBuild:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FBDB00
		Ram Offset 0x180fbe700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverTime
			Type: System.Double
			Default Value: 