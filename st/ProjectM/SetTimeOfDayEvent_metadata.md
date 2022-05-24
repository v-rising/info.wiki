Type: ProjectM.Network.SetTimeOfDayEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Nested Types:
		ProjectM.Network.SetTimeOfDayEvent/SetTimeType

	Field: Year
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Month
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Day
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Hour
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Minute
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Type
		Type: ProjectM.Network.SetTimeOfDayEvent/SetTimeType
		Offset in Defining Type: 0x14
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D8990
		Ram Offset 0x1848d9590
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D8920
		Ram Offset 0x1848d9520
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 