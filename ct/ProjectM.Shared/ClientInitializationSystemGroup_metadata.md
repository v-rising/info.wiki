Type: ProjectM.ClientInitializationSystemGroup:
	Base Class: 
		Unity.Entities.InitializationSystemGroup

	Interfaces:

	Field: _Timer
		Type: System.Diagnostics.Stopwatch
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: LastFrameTimeSeconds
		Type: System.Double
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _NextUpdate
		Type: System.Double
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D211E0
		Ram Offset 0x182d223e0
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D210F0
		Ram Offset 0x182d222f0
		Virtual Method Slot: 13

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
