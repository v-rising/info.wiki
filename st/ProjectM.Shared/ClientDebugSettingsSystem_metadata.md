Type: ProjectM.ClientDebugSettingsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _ClientDebugSettings
		Type: ProjectM.ClientDebugSettings
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_ClientDebugSettings:
		Accessibility: Public
		Return Type: ProjectM.ClientDebugSettings
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x013BF340
		Ram Offset 0x1813bff40
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 13

	Method: TryGetSettings:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013BF5D0
		Ram Offset 0x1813c01d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.ClientDebugSettings
			Default Value: 
	Method: TryGetSettings:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013BF530
		Ram Offset 0x1813c0130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: defaultWorld
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: settings
			Type: ProjectM.ClientDebugSettings
			Default Value: 
	Method: Save:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013BF400
		Ram Offset 0x1813c0000
		Virtual Method Slot: 65535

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
