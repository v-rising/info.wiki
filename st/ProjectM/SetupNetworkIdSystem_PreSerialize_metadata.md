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
		File Offset 0x048DB370
		Ram Offset 0x1848dbf70
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048DB560
		Ram Offset 0x1848dc160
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
