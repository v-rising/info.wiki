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
		File Offset 0x04B61C90
		Ram Offset 0x184b62890
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B61D50
		Ram Offset 0x184b62950
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B61DA0
		Ram Offset 0x184b629a0
		Virtual Method Slot: 13

	Method: GetPacketBookkeeperData:
		Accessibility: Public
		Return Type: ProjectM.Network.PacketBookkeeperData
		File Offset 0x02191920
		Ram Offset 0x182192520
		Virtual Method Slot: 65535

	Method: ClearForUser:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B61C80
		Ram Offset 0x184b62880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userIndex
			Type: System.Int32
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
