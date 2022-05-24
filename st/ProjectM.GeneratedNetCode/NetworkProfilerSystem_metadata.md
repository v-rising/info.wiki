Type: ProjectM.Network.NetworkProfilerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Method: GetProfiler:
		Accessibility: Public
		Return Type: ProjectM.Network.NetProfilerData
		File Offset 0x012F8E70
		Ram Offset 0x1812f9a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netProfilerJobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: AddProfilerJobHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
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
