Type: ProjectM.PlayerInteractionSettings:
	Base Class: 
		System.Object

	Interfaces:
		System.ICloneable

	Nested Types:
		ProjectM.PlayerInteractionSettings/StructData

	Field: TimeZone
		Type: ProjectM.GameTimeZone
		Offset in Defining Type: 0x10
		Has Default: False

	Field: VSPlayerWeekdayTime
		Type: ProjectM.StartEndTimeData
		Offset in Defining Type: 0x18
		Has Default: False

	Field: VSPlayerWeekendTime
		Type: ProjectM.StartEndTimeData
		Offset in Defining Type: 0x20
		Has Default: False

	Field: VSCastleWeekdayTime
		Type: ProjectM.StartEndTimeData
		Offset in Defining Type: 0x28
		Has Default: False

	Field: VSCastleWeekendTime
		Type: ProjectM.StartEndTimeData
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: ProjectM.PlayerInteractionSettings/StructData
		File Offset 0x011FB000
		Ram Offset 0x1811fbc00
		Virtual Method Slot: 65535

	Method: Clone:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x011FADC0
		Ram Offset 0x1811fb9c0
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
