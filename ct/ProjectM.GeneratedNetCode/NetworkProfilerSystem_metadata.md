Type: ProjectM.Network.NetworkProfilerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Method: GetProfiler:
		Accessibility: Public
		Return Type: ProjectM.Network.NetProfilerData
		File Offset 0x0332B3D0
		Ram Offset 0x18332c5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netProfilerJobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: AddProfilerJobHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
