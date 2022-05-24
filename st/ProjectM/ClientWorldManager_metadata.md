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
		File Offset 0x04A0F8A0
		Ram Offset 0x184a104a0
		Virtual Method Slot: 65535

	Method: get_ActiveClientWorld:
		Accessibility: Public
		Return Type: Unity.Entities.World
		File Offset 0x04A0F7C0
		Ram Offset 0x184a103c0
		Virtual Method Slot: 65535

	Method: InitializeGameBootstrap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameBootstrap
			Type: ProjectM.GameBootstrap
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A0F640
		Ram Offset 0x184a10240
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A0F6A0
		Ram Offset 0x184a102a0
		Virtual Method Slot: 9

	Method: DestroyClientWorlds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A0F580
		Ram Offset 0x184a10180
		Virtual Method Slot: 65535

	Method: BeginCreateClientWorlds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A0E7F0
		Ram Offset 0x184a0f3f0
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
		File Offset 0x04A0F3A0
		Ram Offset 0x184a0ffa0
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
		File Offset 0x04A0F6B0
		Ram Offset 0x184a102b0
		Virtual Method Slot: 13

	Method: AddOrUpdatePhysicsSingleton:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A0E6D0
		Ram Offset 0x184a0f2d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A0F760
		Ram Offset 0x184a10360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
