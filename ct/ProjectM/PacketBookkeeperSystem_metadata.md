Type: ProjectM.Network.PacketBookkeeperSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _PacketBookkeeperData
		Type: ProjectM.Network.PacketBookkeeperData
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02AC14D0
		Ram Offset 0x182ac26d0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02AC1590
		Ram Offset 0x182ac2790
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02AC15E0
		Ram Offset 0x182ac27e0
		Virtual Method Slot: 13

	Method: GetPacketBookkeeperData:
		Accessibility: Public
		Return Type: ProjectM.Network.PacketBookkeeperData
		File Offset 0x00D561E0
		Ram Offset 0x180d573e0
		Virtual Method Slot: 65535

	Method: ClearForUser:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC14C0
		Ram Offset 0x182ac26c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userIndex
			Type: System.Int32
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
