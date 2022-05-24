Type: ProjectM.ClientSimulationSystemGroup:
	Base Class: 
		Unity.Entities.SimulationSystemGroup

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
		File Offset 0x013C3340
		Ram Offset 0x1813c3f40
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x013C3250
		Ram Offset 0x1813c3e50
		Virtual Method Slot: 13

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
