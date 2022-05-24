Type: ProjectM.WorldFrameSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IPersistentSystemSerializer

	Field: _WorldFrameSingleton
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x18
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FEC400
		Ram Offset 0x180fed000
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FEC510
		Ram Offset 0x180fed110
		Virtual Method Slot: 13

	Method: get_PersistentIdentifier:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00FEC660
		Ram Offset 0x180fed260
		Virtual Method Slot: 14

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FEC5B0
		Ram Offset 0x180fed1b0
		Virtual Method Slot: 15

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FEC350
		Ram Offset 0x180fecf50
		Virtual Method Slot: 16

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
