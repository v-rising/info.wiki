Type: ProjectM.Network.SetupNetworkIdSystem_PreSerialize:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SetupNetworkIdSystem
		Type: ProjectM.Network.SetupNetworkIdSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _SetupNetworkIdQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021347A0
		Ram Offset 0x1821359a0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02134990
		Ram Offset 0x182135b90
		Virtual Method Slot: 13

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
