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
		File Offset 0x027E8B80
		Ram Offset 0x1827e9d80
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027E8C90
		Ram Offset 0x1827e9e90
		Virtual Method Slot: 13

	Method: get_PersistentIdentifier:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x027E8DE0
		Ram Offset 0x1827e9fe0
		Virtual Method Slot: 14

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027E8D30
		Ram Offset 0x1827e9f30
		Virtual Method Slot: 15

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027E8AD0
		Ram Offset 0x1827e9cd0
		Virtual Method Slot: 16

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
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
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
