Type: ProjectM.StartEndTimeData:
	Base Class: 
		System.Object

	Interfaces:
		System.ICloneable

	Nested Types:
		ProjectM.StartEndTimeData/StructData

	Field: StartHour
		Type: System.Byte
		Offset in Defining Type: 0x10
		Has Default: False

	Field: StartMinute
		Type: System.Byte
		Offset in Defining Type: 0x11
		Has Default: False

	Field: EndHour
		Type: System.Byte
		Offset in Defining Type: 0x12
		Has Default: False

	Field: EndMinute
		Type: System.Byte
		Offset in Defining Type: 0x13
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: ProjectM.StartEndTimeData/StructData
		File Offset 0x00BD8C20
		Ram Offset 0x180bd9820
		Virtual Method Slot: 65535

	Method: CopyTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD8C50
		Ram Offset 0x180bd9850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: from
			Type: ProjectM.StartEndTimeData
			Default Value: 
	Method: Clone:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x00BD8C10
		Ram Offset 0x180bd9810
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
