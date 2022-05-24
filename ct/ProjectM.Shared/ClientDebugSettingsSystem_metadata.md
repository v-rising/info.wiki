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
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D20000
		Ram Offset 0x182d21200
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 13

	Method: TryGetSettings:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02D20290
		Ram Offset 0x182d21490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.ClientDebugSettings
			Default Value: 
	Method: TryGetSettings:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02D201F0
		Ram Offset 0x182d213f0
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
		File Offset 0x02D200C0
		Ram Offset 0x182d212c0
		Virtual Method Slot: 65535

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
