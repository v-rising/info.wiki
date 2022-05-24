Type: ProjectM.Network.SerializeAndSendClientEventsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Static Field: MAX_PACKET_SIZE
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1024

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ClientBootstrapSystem
		Type: ProjectM.ClientBootstrapSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ByteBuffer
		Type: Unity.Collections.NativeArray`1<System.Byte>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047F43A0
		Ram Offset 0x1847f4fa0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047F44E0
		Ram Offset 0x1847f50e0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047F4520
		Ram Offset 0x1847f5120
		Virtual Method Slot: 13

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
