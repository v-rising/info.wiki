Type: ProjectM.ClientWorldManager:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ClientWorldManager/<>c__DisplayClass11_0
		ProjectM.ClientWorldManager/<>c__DisplayClass11_1

	Field: _GameBootstrap
		Type: ProjectM.GameBootstrap
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ClientWorlds
		Type: ProjectM.CustomWorld[]
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _SteamPlatform
		Type: ProjectM.Auth.SteamPlatformSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_ClientWorldCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x024715C0
		Ram Offset 0x1824727c0
		Virtual Method Slot: 65535

	Method: get_ActiveClientWorld:
		Accessibility: Public
		Return Type: Unity.Entities.World
		File Offset 0x024714E0
		Ram Offset 0x1824726e0
		Virtual Method Slot: 65535

	Method: InitializeGameBootstrap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameBootstrap
			Type: ProjectM.GameBootstrap
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02471360
		Ram Offset 0x182472560
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x024713C0
		Ram Offset 0x1824725c0
		Virtual Method Slot: 9

	Method: DestroyClientWorlds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024712A0
		Ram Offset 0x1824724a0
		Virtual Method Slot: 65535

	Method: BeginCreateClientWorlds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02470510
		Ram Offset 0x182471710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numClientWorlds
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: canAutoConnect
			Type: System.Boolean
			Default Value: 
	Method: CreateWorld:
		Accessibility: Private
		Return Type: ProjectM.CustomWorld
		File Offset 0x024710C0
		Ram Offset 0x1824722c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: allSystems
			Type: System.Collections.Generic.IReadOnlyList`1<System.Type>
			Default Value: 
		Parameter 1:
			Name: i
			Type: System.Int32
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x024713D0
		Ram Offset 0x1824725d0
		Virtual Method Slot: 13

	Method: AddOrUpdatePhysicsSingleton:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024703F0
		Ram Offset 0x1824715f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02471480
		Ram Offset 0x182472680
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
